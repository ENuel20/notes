# Walkthrough of the two kernel-doc patches

This note explains the two local commits on
`docs-next-trace-event-fn-revision`. They are based on `docs/docs-next` and
remain local for review; nothing has been sent to a mailing list.

The patches are intentionally separate:

1. `docs: kdoc: handle nested commas in CMatch arguments`
2. `docs: kdoc: handle TRACE_EVENT_FN() with CMatch`

Patch 1 fixes a general tokenizer issue. Patch 2 relies on that behavior to
rewrite syscall and tracepoint macros with declarative `CMatch` rules, as
Mauro recommended.

## Background: how CMatch sees a macro call

`CMatch` finds a macro name and uses the `CTokenizer` from
`tools/lib/python/kdoc/c_lex.py` to locate its balanced parentheses. It then
uses `CTokenArgs` to split the outer call into arguments. Replacement
backreferences such as `\1` and `\2` refer to those top-level arguments;
they are not regex capture groups.

For example, the outer arguments in this call are:

```c
WRAP(a, inner(b, c), d)
```

They should be `a`, `inner(b, c)`, and `d`. The comma in the nested call must
not create another outer argument.

## Patch 1: nested commas in CMatch arguments

### Before

`CTokenArgs.groups()` already tracked nested delimiters with `inner_level`,
but its separator check did not use that depth. When it saw commas, it split
even when the comma was inside a nested call. For the example above, a
replacement using `\1`, `\2`, and `\3` could therefore associate the
backreferences with the wrong text. The third outer argument, `d`, was no
longer reliably argument 3.

### Change

In `CTokenArgs.groups()`, the separator condition now requires the nesting
level to be zero before a delimiter is counted:

```python
if (inner_level == 0 and tok.value == delim and
        tok.kind in [CToken.PUNC, CToken.ENDSTMT]):
```

As the token loop enters nested parentheses, brackets, or braces,
`inner_level` increases; when it leaves them, the level decreases. Delimiters
inside those constructs stay in the current captured group. Only delimiters
at the outer call level divide the macro arguments.

This is a general CMatch/tokenizer correction, rather than a tracepoint-only
special case. Keeping it in patch 1 follows Mauro's request to handle a
nested-comma tokenizer problem separately from the tracepoint conversion.

### Regression test

`test_sub_nested_commas()` in `tools/unittests/test_cmatch.py` substitutes
the three outer arguments of a call whose second argument contains a nested
two-argument call:

```python
line = f"{self.MACRO}(a, inner(b, c), d)"
result = self.matcher.sub(r"\1|\2|\3", line)
```

It checks that the middle capture remains `inner(b, c)` and the final
capture remains `d`.

## Patch 2: normalize syscall and tracepoint macros with CMatch

The original parser had special procedures for syscalls and tracepoints.
Mauro asked for these rewrites to use `CMatch`, so the tokenizer handles
nested C syntax instead of growing more hand-written regex and string
processing.

### `tools/lib/python/kdoc/c_lex.py`: selected trimmed backreferences

Before patch 2, `CTokenArgs` supported numeric references such as `\1` and a
greedy final reference such as `\N+`. The new `\N-` form asks it to trim
leading and trailing `SPACE` tokens from that selected argument before
inserting it into the replacement. Whitespace inside the argument is
preserved, and references without `-` keep their existing behavior.

This is useful when building a C identifier from a literal prefix plus a
macro argument. C macro calls commonly have whitespace after commas, so an
untrimmed capture could produce `trace_ event`. With the marked reference,
`trace_\1-` produces `trace_event`. The marker is part of the replacement
syntax; it is not included in the generated C text.

### `tools/lib/python/kdoc/xforms_lists.py`: declarative rewrites

Before patch 2, the function transformation list did not convert syscall or
tracepoint declarations. The parser called custom routines instead. Patch 2
adds CMatch rules to `function_xforms`:

| Declaration macro | Arguments used | Normalized prototype |
| --- | --- | --- |
| `SYSCALL_DEFINE0(name)` | syscall name | `long sys_name(void)` |
| `SYSCALL_DEFINE1` through `SYSCALL_DEFINE6` | syscall name, then type/name pairs | `long sys_name(type name, ...)` |
| `TRACE_EVENT*` | event name and `TP_PROTO` | `static inline void trace_event(proto)` |
| `DEFINE_EVENT*` | template, event name, and `TP_PROTO` | `static inline void trace_event(proto)` |
| `DEFINE_SINGLE_EVENT` | event name and `TP_PROTO` | `static inline void trace_event(proto)` |

`DEFINE_EVENT*` has a different argument numbering because its first
argument is the template name. The rules use trimmed argument references for
the generated name and prototype. The `TP_PROTO` rule uses `\0` to replace
the wrapper with all of its contents, including a multi-parameter list.

The `tracepoint_pattern` and `tracepoint_match` CMatch are also added to
identify supported tracepoint declarations. This is how the parser knows to
expect the generated `trace_` name while the kernel-doc comment documents
the short event name.

### `tools/lib/python/kdoc/kdoc_parser.py`: remove procedural munging

Before patch 2, `syscall_munge()` used string replacements and counted
commas to convert syscall declarations. `tracepoint_munge()` used regexes to
extract an event name and text from `TP_PROTO()`. `process_proto_function()`
selected between those functions using special-case checks.

Patch 2 removes both methods. `process_proto_function()` now uses the
transformation set's tracepoint matcher to prefix the expected identifier
with `trace_`, then passes the source declaration through `dump_function()`.
That method applies `CTransforms`, where the new CMatch rules convert the
macro into an ordinary function prototype before the generic function
parser reads it.

Regexes remain in the generic prototype parser. Mauro's recommendation here
was specifically to move special syscall and tracepoint macro parsing into
the C tokenizer and CMatch transformations, avoiding more bespoke regex
logic for those constructs.

### `tools/unittests/test_kdoc_parser.py`: end-to-end coverage

The new `TestSpecialFunctionMacros` class tests parsed kernel-doc entries:

* `test_trace_event_fn()` checks the reported `gpu_power_status` event is
  recognized as `trace_gpu_power_status`, with its documented parameters
  and no warnings.
* `test_syscall_define_zero()` checks the zero-argument syscall becomes
  `sys_demo` with a `void` parameter list.
* `test_syscall_define_three()` checks that three syscall type/name pairs
  become a normal function prototype and preserve the `sys_demo` name.

These parser tests complement patch 1's focused CMatch test: patch 1 checks
argument grouping, while patch 2 checks that complete declarations are
normalized and accepted by kernel-doc.

## Why `c_lex.py` appears in both commits

Both patches need edits to the same helper module, but they solve separate
problems. Patch 1 fixes which commas count as outer argument separators.
Patch 2 adds opt-in trimming for selected captured arguments, needed to
construct clean C identifiers and parameter declarations. Keeping the
commits separate lets reviewers inspect the general tokenizer fix before the
transformations that depend on it.

## Checks run

The focused suites were run together:

```sh
python3 -m unittest tools.unittests.test_cmatch tools.unittests.test_kdoc_parser
```

They passed 113 tests with 4 expected failures. `git diff --check` passed as
well.
