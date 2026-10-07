  Yes, Syzbot has a built-in automated patch testing service specifically designed to test fixes on its own VM infrastructure before patches are
  submitted to maintainers.

  Here is the complete process of how Syzbot verifies a bug, how it tests candidate patches, and the exact steps developers follow.
  ──────
  ### 1. How Syzbot Automated Testing Works

  When Syzbot discovers a crash and generates a reproducer (either a syzkaller program or a standalone C reproducer), it keeps track of:

  • The base git repository and commit where the bug occurred.
  • The exact kernel configuration (.config).
  • The compiler version and syzkaller reproducer script.

  Developers can ask Syzbot to:

  1. Apply a candidate patch to the affected kernel.
  2. Build the kernel with the exact crash .config.
  3. Boot the patched kernel in its VM cluster.
  4. Execute the reproducer to see if the bug still triggers.
  ──────
  ### 2. How to Request Syzbot to Test a Patch

  You trigger a Syzbot test by replying to the original bug email thread that Syzbot sent to the mailing list (e.g., linux-wireless@vger.kernel.org,
  netdev@vger.kernel.org).

  On the Syzbot bug page:
  👉 https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c

  There is a section titled "Discussions" which links to the public lore / vger email thread and shows the bot's email address:
  syzbot+2ad5f42cd6ca88f0107c@syzkaller.appspot.com

  There are two primary methods to request a test:

  #### Method A: Public Git Branch (Recommended for clean trees)

  You push your branch to any publicly reachable git repository (e.g. GitHub, GitLab, or git.kernel.org) and send an email reply containing:

    #syz test: git://github.com/your-username/linux.git upstream-fix-reg-deadlock

  (or specify a git commit hash instead of a branch name).

  #### Method B: Inline Patch Diff

  You can send the email directly to the thread with #syz test followed by the raw unified git diff in the body of the message:

    #syz test: git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git master

    diff --git a/net/wireless/core.c b/net/wireless/core.c
    ...

  (If you omit the git URL, Syzbot defaults to testing against the exact tree and commit where the latest crash occurred, e.g., the net or upstream
  tree).
  ──────
  ### 3. What Syzbot Does in the Background

  │ Diagram exceeds terminal width (224 > 153 cols)
  │ Displayed as code block. Widen terminal to view inline.

    flowchart TD
        Email["Developer sends email with '#syz test'"] --> Bot["Syzbot parser validates syntax"]
        Bot --> Queue["Test queued in Syzbot scheduler"]
        Queue --> Build["VM checks out tree, applies patch & builds kernel (.config)"]
        Build --> Boot["QEMU/KVM instance boots new bzImage"]
        Boot --> Repro["Runs crash reproducer in loop (20m - 1h)"]
        Repro --> Check{"Did bug trigger?"}
        Check -- Yes --> Fail["Syzbot replies: 'crash occurred / still reproducible'"]
        Check -- No --> Pass["Syzbot replies: 'OK / bug not reproduced' + provides Tested-by tag"]

  1. Build Verification: Syzbot builds the kernel. If the patch fails to compile, it replies immediately with build errors.
  2. Reproducer Execution: Syzbot boots the VM and runs the reproducer repeatedly for up to an hour under full lockdep/KASAN instrumentation.
  3. Reply: Syzbot posts its findings as a reply to the email thread:
      • If the bug still happens: It includes the crash call trace.
      • If the bug is resolved: It responds with:
      │ "Hello,
      │ syzbot has tested the proposed patch and the bug was not reproduced.
      │ Tested-by: syzbot+2ad5f42cd6ca88f0107c@syzkaller.appspot.com"


  ──────
  ### 4. Standard Workflow for Verifying & Closing a Syzbot Bug

    [Phase 1: Local Verification]
      └── Reproduce locally in QEMU VM
      └── Apply fix
      └── Verify 0 hung tasks & 0 lockdep splats (done!)

    [Phase 2: Syzbot Remote Test]
      └── Send `#syz test` to syzbot email thread
      └── Syzbot tests in its Google Cloud infrastructure
      └── Syzbot awards `Tested-by: syzbot+...`

    [Phase 3: Upstream Submission]
      └── Add commit message with:
            Reported-by: syzbot+2ad5f42cd6ca88f0107c@syzkaller.appspot.com
            Closes: https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c
            Tested-by: syzbot+2ad5f42cd6ca88f0107c@syzkaller.appspot.com
            Fixes: f4e72e375807 ("wifi: cfg80211: check channel list asynchronously")
      └── Submit patch to linux-wireless / netdev

    [Phase 4: Automatic Bug Closure]
      └── Maintainer (Johannes Berg / Jakub Kicinski) merges the commit
      └── Once commit lands in mainline/net tree, Syzbot detects the commit and automatically marks the bug CLOSED/FIXED.
  ──────
  ### 5. Important Rules & Caveats

  1. Email Thread Integrity: The #syz test command must be sent as an in-reply-to message on that specific thread, and syzbot+<hash>@... must be in To:
  or Cc:.
  2. Do Not Test Other Bugs on the Same Thread: Each Syzbot bug has a unique email alias (e.g. 2ad5f42cd6ca88f0107c). Testing on that address only runs
  the reproducer for that specific bug.
  3. #syz test Does Not Close the Bug: A successful #syz test only confirms the patch works. The bug status on the dashboard remains "open" until the
  patch actually lands in git with the Closes: or Reported-by: tag.
  4. Rate Limiting: Syzbot allows a developer up to a few active test requests at a time to prevent queue starvation.
