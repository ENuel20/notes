# How the kernel-doc parser works

This guide follows the Python kernel-doc implementation in this checkout. It
explains how a documentation comment becomes a structured item, how regexes
and `CMatch` participate, and why the nested-comma fix matters to the
tracepoint patch you sent for review.

The parser is deliberately not a full C compiler. It recognizes kernel-doc
comments, gathers the declaration that follows each comment, normalizes some
kernel-specific declaration macros, and extracts enough structure to check
and render the documentation.

## The moving parts

| File | Responsibility |
| --- | --- |
| `tools/lib/python/kdoc/kdoc_parser.py` | Reads source lines, runs the kernel-doc state machine, interprets comment sections, gathers prototypes, validates names and parameters, and creates output items. |
| `tools/lib/python/kdoc/xforms_lists.py` | Holds ordered transformations for structs, functions, and variables. It uses both token-aware `CMatch` rules and ordinary `KernRe` regex rules. |
| `tools/lib/python/kdoc/c_lex.py` | Defines C tokens, tokenizes source, tracks delimiter nesting, and implements `CMatch` and its argument substitution helper. |
| `tools/lib/python/kdoc/kdoc_re.py` | Wraps Python regular expressions in `KernRe`, including compilation caching and a saved last match. |
| `tools/lib/python/kdoc/kdoc_item.py` | Stores a parsed declaration and its documentation in a structured `KdocItem`. |
| `tools/lib/python/kdoc/kdoc_output.py` | Filters and renders items, primarily as ReST or man-page output, and reports relevant warnings. |
| `tools/lib/python/kdoc/kdoc_files.py` | Coordinates files, parser configuration, transformations, and output. |
| `tools/unittests/test_kdoc_parser.py` | Exercises the end-to-end parser, including comment parsing and declaration handling. |
| `tools/unittests/test_cmatch.py` | Tests nested-delimiter matching and substitutions. |
| `tools/unittests/test_tokenizer.py` | Tests token kinds, token nesting levels, and source cleanup. |

The key distinction is that `kdoc_parser.py` decides **what** declaration and
documentation are being parsed, while `xforms_lists.py` and `c_lex.py` help
turn unusual declaration syntax into a form that the ordinary function or
data parser can consume.

## End-to-end flow

The high-level path is:

```text
C/header source
    |
    v
KernelDoc.parse_kdoc()       reads one source line at a time
    |
    v
state machine                recognizes /** comment, sections, then prototype
    |
    v
process_proto_function()     accumulates a declaration, possibly across lines
    |
    v
CTransforms.apply("func")   normalizes declaration macros and attributes
    |
    v
dump_function()              identifies return type, name, and argument text
    |
    v
create_parameter_list()      records argument names/types and checks @docs
    |
    v
KdocItem                     stores structured parsed data
    |
    v
kdoc_output.py                filters and renders the item
```

`parse_kdoc()` is a state machine rather than a single regex over a whole
file. Its states include `NORMAL`, `NAME`, `BODY`, `DECLARATION`, and `PROTO`.
In `NORMAL`, it ignores ordinary source until a kernel-doc comment begins. In
`NAME`, it reads the documented identifier. In `BODY`, it collects prose,
`@parameter:` descriptions, and named sections. In `PROTO`, it gathers the
following C declaration until a terminator such as `;` or `{` is found.

For example:

```c
/**
 * device_start - start a device
 * @dev: device to start
 *
 * Returns zero on success or a negative error code.
 */
int device_start(struct device *dev);
```

The comment sets the expected identifier to `device_start`, records the short
description and `@dev` text, and then the parser collects the prototype. The
function parser obtains the name `device_start`, return type `int`, and
argument declaration `struct device *dev`. It checks that the prototype name
matches the documented name and that the argument has a matching description.
The resulting `KdocItem` contains the name, type, source file and line,
sections, parameter list, types, descriptions, and warnings.

The output module later turns that structured item into documentation. This
separation matters: a parser warning can be stored with an item and only shown
if the selected output mode includes that symbol.

## Regexes and `KernRe`

Regexes are still used throughout kernel-doc. They are useful for local
patterns such as recognizing a comment line, parsing a section tag, or
splitting a normalized function prototype. They become fragile when asked to
understand arbitrarily nested C delimiters.

`KernRe` in `kdoc_re.py` is a small wrapper around Python's `re` module. It
compiles a pattern, normally caches it, and exposes operations such as
`match()`, `search()`, `sub()`, and `split()`. A successful `match()` or
`search()` stores the match object, so code can then read `group(1)`,
`group(2)`, and so on. `KernRe` objects can also be concatenated with `+` to
assemble larger patterns.

Common regex pieces in this parser include:

| Pattern | Meaning |
| --- | --- |
| `^` and `$` | Start and end of the string or line, depending on flags. |
| `\w+` | One or more word characters, used for identifiers. |
| `\s*` | Zero or more whitespace characters. |
| `(...)` | A capturing group; its text is available as `group(n)`. |
| `(?:...)` | A grouping used for alternation or repetition without capturing. |
| `.*?` | Any text, as little as possible, until the rest of the pattern matches. |
| `\b` | A word boundary, useful for avoiding a match inside a longer identifier. |

For example, a simplified declaration-name pattern might be:

```python
r"^([\w\s*]+)\s+(\w+)\s*\((.*)\)"
```

The first group loosely captures a return type, the second captures a
function name, and the last captures argument text. The actual parser has
several patterns because C declarations include pointer returns, function
pointers, qualifiers, and other forms.

The old tracepoint handling used patterns like:

```python
KernRe(r"TRACE_EVENT\((.*?),")
KernRe(r"TP_PROTO\((.*?)\)")
```

They search for a macro name and text up to a comma or closing parenthesis.
That is a reasonable shortcut only when the text inside does not itself
contain nested parentheses or commas. `TP_PROTO()` contains a C parameter
list, and a parameter can itself contain nested syntax. A regular expression
that stops at the first comma or `)` can therefore stop at the wrong place.

The point of Mauro's feedback is not to remove every regex from kernel-doc.
The normal declaration parser still uses regexes. It is to avoid adding
another layer of custom regex surgery for C macro arguments when `CMatch` and
the tokenizer are meant to handle balanced delimiters.

## `CTokenizer`: turning source into tokens

`CTokenizer` in `c_lex.py` scans source using an ordered list of regex token
patterns. It emits `CToken` objects, including token kinds such as:

* `NAME` for identifiers such as `TRACE_EVENT_FN` or `gpu_power_status`;
* `BEGIN` and `END` for `(`, `)`, `[`, `]`, `{`, and `}`;
* `PUNC` for commas and periods;
* `STRING`, `CHAR`, and `NUMBER` for literals and numeric constants;
* `SPACE` and `COMMENT` for whitespace and comments.

Each token has a nesting level tuple: bracket, parenthesis, and brace depth.
For example, in `outer(a, inner(b, c))`, the comma after `a` is at the outer
call's depth, while the comma between `b` and `c` is one level deeper. The
tokenizer also removes C line continuations and, when converted back to text,
can remove private struct/union members marked by special comments.

The tokenizer does not decide what a macro means. It provides a structural
view of the text so the matcher can distinguish delimiters belonging to the
outer macro from delimiters inside its arguments.

## `CMatch`: regex to find the name, tokens to match the call

`CMatch` is a hybrid helper, not a replacement for all regex use. Its regex
identifies a token name, then its scanner logic finds the matching opening and
closing delimiter while accounting for nested parentheses, brackets, and
braces.

For example:

```python
CMatch("DECLARE_BITMAP").sub(
    r"unsigned long \1[BITS_TO_LONGS(\2)]",
    "DECLARE_BITMAP(bitmap, 256)",
)
```

Conceptually, the result is:

```c
unsigned long bitmap[BITS_TO_LONGS(256)]
```

Here, `CMatch("DECLARE_BITMAP")` locates the invocation and finds its
balanced parentheses. The replacement's `\1` means the first top-level
macro argument (`bitmap`), and `\2` means the second (`256`). These are
**macro-argument backreferences**, not capture groups from the regex passed
to `CMatch`.

The backreference forms are:

* `\0`: all text inside the matched outer delimiters;
* `\1`, `\2`, and so on: top-level arguments, numbered from one;
* `\N+`: a greedy final capture that absorbs remaining delimited arguments.

For a brace-delimited block, `CTokenArgs` uses semicolons as separators. For
parenthesized macro calls, it uses commas. Square-bracket captures are not
split into numbered arguments by this helper.

`CMatch._search()` returns balanced macro invocations. `CMatch.sub()` then
uses `CTokenArgs` to split the matched invocation into arguments, substitutes
the requested backreferences, and joins the untouched source around the
replacement. Since it can accept an existing `CTokenizer`, successive
`CMatch` transformations can operate on the same token stream rather than
re-tokenizing after every rule.

## Why nested commas broke the proposed conversion

Consider this test-shaped call:

```c
WRAP(a, inner(b, c), d)
```

The outer macro has three arguments:

1. `a`
2. `inner(b, c)`
3. `d`

Before the staged tokenizer fix, `CTokenArgs.groups()` noticed nested
delimiters but still treated every comma as a separator. A substitution such
as:

```python
CMatch("WRAP").sub(r"\1|\2|\3", "WRAP(a, inner(b, c), d)")
```

incorrectly produced:

```text
a| inner(b| c)
```

The comma inside `inner()` had shifted the argument numbering, so the third
capture no longer referred to `d`. That makes token-aware transformations
unreliable for tracepoint and syscall macros: their macro arguments commonly
contain nested calls and parameter lists.

The staged change in this checkout makes a comma or semicolon a separator
only when `inner_level == 0`. It leaves nested delimiters and their commas in
the current argument. The same substitution then produces:

```text
a| inner(b, c)| d
```

The change is staged in `tools/lib/python/kdoc/c_lex.py`, with the regression
case in `tools/unittests/test_cmatch.py`. It has not been committed or sent
anywhere. The targeted command already run was:

```sh
python3 tools/unittests/test_cmatch.py
```

It passed all 36 tests in that file.

## The tracepoint declaration being fixed

The documented event in your report looks like this:

```c
/**
 * gpu_power_status - called when hardware turns on or off
 * @dev: pointer to device
 * @shader_bitmap: bitmap
 */
TRACE_EVENT_FN(gpu_power_status,
    TP_PROTO(const struct device *dev, u64 shader_bitmap),
    TP_ARGS(dev, shader_bitmap),
    /* more trace event fields and callbacks */
);
```

The documentation uses the short event identifier `gpu_power_status`, but
the generated tracepoint function is named `trace_gpu_power_status`. The
parser's generic function check compares the documented identifier with the
name in the normalized prototype, so tracepoint handling must account for
that naming convention as well as normalize the macro.

The original handler recognizes `TRACE_EVENT`, `DEFINE_EVENT`, and
`DEFINE_SINGLE_EVENT`. It does not recognize `TRACE_EVENT_FN` and related
forms. When it misses the macro, the generic function parser sees
`TRACE_EVENT_FN` as the declaration name and reports that it expected a
prototype for `gpu_power_status` instead.

For a `TRACE_EVENT*` family macro, the first top-level macro argument is the
event name and the second is the `TP_PROTO(...)` wrapper. A structural
transformation can conceptually do this:

```text
TRACE_EVENT_FN(gpu_power_status, TP_PROTO(const struct device *dev, u64 shader_bitmap), ...)
        |
        | CMatch captures top-level arguments 1 and 2
        v
static inline void trace_gpu_power_status(TP_PROTO(const struct device *dev, u64 shader_bitmap))
        |
        | CMatch unwraps TP_PROTO(...)
        v
static inline void trace_gpu_power_status(const struct device *dev, u64 shader_bitmap)
```

For `DEFINE_EVENT(template, event, proto, args)`, the event name and prototype
are arguments 2 and 3, because the template name comes first. That is why
`DEFINE_EVENT` needs a different replacement from `TRACE_EVENT*` forms.

This is a conceptual sketch, not a finished rule list. The revision still
needs to decide how to cover all relevant variants, how to report an
unrecognized tracepoint form, and how to update the expected short
documentation identifier to the `trace_` name. The conversion should preserve
existing `TRACE_EVENT`, `DEFINE_EVENT`, and syscall behavior while adding the
reported `TRACE_EVENT_FN` family support.

## How `SYSCALL_DEFINE*` fits in

The email patch also moved syscall normalization into the transform layer.
For example:

```c
SYSCALL_DEFINE3(setpriority, int, which, int, who, int, niceval)
```

should become a normal-looking prototype:

```c
long sys_setpriority(int which, int who, int niceval)
```

Each syscall argument is represented by a type/name pair. After fixing
nested-comma splitting, a `CMatch` replacement for a fixed arity can select
the syscall name and each type/name pair. `SYSCALL_DEFINE0` needs special
handling because it has no type/name pairs and must become a `void` parameter
list. The generic kernel macros currently define arities zero through six.

For illustration, an arity-three rule would have the shape:

```python
(CMatch("SYSCALL_DEFINE3"),
 r"long sys_\1(\2 \3, \4 \5, \6 \7)")
```

This depends on `CTokenArgs` correctly preserving commas inside nested types,
such as function-pointer declarations. Separate explicit rules by arity are
one straightforward approach; the final design should fit the existing
transform conventions and tests.

## Why `xforms_lists.py` is the right layer for these conversions

`CTransforms` groups transformation rules into `struct_xforms`,
`function_xforms`, and `var_xforms`. `apply("func", prototype)` walks the
function list in order. Most rules use `CMatch`; some use `KernRe` for
patterns that do not need nested C syntax.

The distinction in `apply()` is important:

```python
for search, subst in self.xforms[xforms_type]:
    if isinstance(search, KernRe):
        source = str(source)
    source = search.sub(subst, source)
```

`CMatch.sub()` can consume and return a `CTokenizer`. `KernRe` operates on a
string, so the transform layer converts the token stream back to text before
applying a regex. The output of all transforms is then returned as a string
for `dump_function()`.

This design lets declarative rules share a common application path. It also
means rule order matters. A macro should be rewritten while its macro
arguments are still available; a later rule might otherwise strip a keyword
or transform part of the invocation first.

The intended direction from Mauro's review is to express the syscall and
tracepoint rewrites as `CMatch` rules rather than adding hand-written
`syscall_munge()` and `tracepoint_munge()` routines that inspect raw text.
The regex-based generic prototype parser remains downstream and is a separate
piece of the cleanup.

## What to understand before changing the patch

When reviewing the next version, follow each of these questions through the
code and tests:

1. **Does the tokenizer preserve nesting?** A comma inside `TP_PROTO(...)`, a
   function-pointer type, or another nested macro must stay inside that
   argument.
2. **Do replacement indices match the macro definition?** `TRACE_EVENT*`
   takes event name then prototype; `DEFINE_EVENT*` takes template, event
   name, then prototype; syscall macros use a name followed by type/name
   pairs.
3. **Does the transformed text look like an ordinary declaration?** The
   generic parser should receive a function name, a return type, and a
   parameter list, not the original macro token or `TP_PROTO` wrapper.
4. **Does identifier checking still work?** The docs say
   `gpu_power_status`; the normalized callable name is
   `trace_gpu_power_status`.
5. **Are diagnostics retained?** An unsupported or malformed tracepoint macro
   should not silently turn into a plausible but wrong declaration.
6. **Are existing forms protected?** Tests should cover ordinary functions,
   `TRACE_EVENT`, `DEFINE_EVENT`, `SYSCALL_DEFINE0`, and a nonzero syscall
   arity in addition to `TRACE_EVENT_FN`.
7. **Are the logical changes separated?** If the nested-comma behavior is
   corrected, it belongs in its own preparatory patch. The tracepoint/syscall
   conversion can then depend on it.

The two useful focused test commands are:

```sh
python3 tools/unittests/test_cmatch.py
python3 tools/unittests/test_kdoc_parser.py
```

The first checks token-aware matching and substitution. The second checks the
full path from a kernel-doc comment and source declaration to a parsed item.
The full unit-test driver is `python3 tools/unittests/run.py`.

## Current state of this work

The active branch is `docs-next-trace-event-fn-revision`, based on
`docs/docs-next`. The existing submitted tracepoint change is on
`docs-next-trace-event-fn`; this branch is where a reviewed revision can be
prepared. The only staged changes at the time this guide was written are the
nested-comma condition and its regression test. No patch has been committed
from those staged changes, and nothing has been sent to the mailing list.

The immediate next step is for you to review this explanation and the staged
tokenizer diff. After that, you can decide whether to continue with the
separate tokenizer patch and the `CMatch`-based tracepoint revision.
