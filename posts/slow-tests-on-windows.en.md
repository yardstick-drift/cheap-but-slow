# Our tests went from over an hour to five hours. How we found where the time went

[Chinese original](slow-tests-on-windows.md)

2026-12-22

## Summary

We have a set of tests written in shell that run under Git Bash on Windows. Within two days, the full check grew from about 1.4 hours to 5 hours. The obvious suspects were generous wait times, slow containers and a slow disk. We measured a few groups of tests. None of the three explained the time spent, while the cost of creating a process turned out to be surprisingly high. Moving one group of tests into a Linux container cut it from 2670 seconds to about 31 seconds, with no loss in what was being verified. Why the full check slowed down so much within two days cannot be fully broken down from the records we have.

About six weeks later we measured again for this post. On the same Windows machine, the cost of creating a process had fallen to roughly one eighth of what it was, and we do not know why. Please read this as a way of finding the cause, and measure the numbers on your own machine.

## What happened

The tests exercise an installation script. They set up fake external commands, run the script and check the result.

A second kind of test checks the tests themselves. It breaks the script on purpose and confirms that the matching test really fails. There were 110 tests of this kind at the time, and each one started the test script from scratch. That is convenient to write, but it creates a large number of short-lived processes.

We have one complete record of the full check for each of three consecutive days: about 1.4 hours, 3.1 hours and 5 hours. In the last run, almost all of the time went into the shell test step.

## How we found the cause

**First, see who is spending the time.** We put a few timing wrappers at the front of PATH to record how long each container command, wait command and Python call took. One group of tests ran for 15 minutes. In that time the container command was called only 2 times, for about 5 seconds in total. The wait command was called 0 times, and Python took about 3 seconds altogether. The wrappers accounted for far less than the elapsed time, which meant that most of the time in this group was going somewhere other than these commands. The shell itself was the main suspect.

There is an easy mistake here. In Git Bash, directories in PATH must be written in the form that starts with a slash. If you write a drive letter and a colon, the colon is treated as a separator and the wrappers never take effect. The log stays empty, which looks exactly as if nobody had called anything.

**Next, rule out the disk.** For one shorter group of tests, putting the temporary directory on a solid state drive took 182 seconds, and putting it on a hard disk took 158 seconds. Each was measured only once, and the slower disk came out ahead, so we saw no sign that changing disks would help.

**Finally, measure process creation directly.** We ran a command that does nothing in a loop and worked out the average time per call.

| Each action | Windows at the time | Linux container at the time |
|---|---:|---:|
| Run an empty cmd from PowerShell | 65 ms | not measured |
| Run `/usr/bin/true` in Git Bash | 124 ms | 0.35 ms |
| Capture output through a subshell in Git Bash | 97 ms | not measured |
| Start a new bash in Git Bash | 178 ms | not measured |

For an empty command, the two sides were about 350 times apart. Running cmd from PowerShell also took 65 ms, so Git Bash was not the only slow part. A single call looks cheap. After thousands of them, a test run is measured in hours.

## How we fixed it

We moved the tests that create many processes into a Linux container. We take a fixed copy of the source first and place it in the container's own file system. The tests read that copy.

| Test group | Windows | Linux container |
|---|---:|---:|
| The longer group | 2670 seconds | about 31 seconds |
| The shorter group | 138 seconds to 182 seconds | 2 seconds |

Faster does not mean the tests still work, so we checked three more things.

* **Compare the results one by one.** For both groups we compared passes, failures and skips with the original run. The only difference was one test that went from skipped to passed. Git Bash cannot create symbolic links on this machine, so that test had never really run on Windows.
* **Confirm that what should fail still fails.** These two groups have 32 tests that break the script on purpose, and all of them failed in the container. In 31 tests the failure message matched the original word for word. The other one differed only in a randomly generated directory name.
* **Use the real tools.** Where the tests relied on a real tool, the container has the real one too. We did not swap in a fake for convenience.

Tests that depend on Windows behaviour stayed where they were, such as path conversion and signal handling. Passing on Linux says nothing about Windows.

Later we moved other shell tests as well, and the full check went from about 3 hours to about 1.7 hours. The two runs did not contain exactly the same tests, so these figures only show the direction. The largest remaining piece is what still runs on Windows. The part of that same test script that stays on Windows takes about 43 minutes on its own.

## Two problems the move brought to light

**A skipped test may never have been right.** One test had always shown as skipped on Windows. The first time it really ran, on Linux, it failed. The script behaved correctly. The message text the test expected was wrong. A skipped test never tells you that it is wrong.

**A pipeline with a search that stops early can occasionally misjudge.** With pipefail on, the first line below can go wrong. When grep finds its target it exits early while the program before it is still writing. That program receives SIGPIPE and the whole pipeline counts as a failure. The text was found, yet the result says it was not.

```bash
producer | grep -q pattern
grep -q pattern < <(producer)
```

We wrote a separate piece of code to reproduce this. On an idle machine it was wrong 45 times when run 2000 times. Under load it was wrong 320 times when run 2000 times. With the second form it was wrong 0 times in both cases. If the condition is the reverse, "this should not appear", the same problem lets a test pass when it should fail, which is harder to notice.

## About six weeks later, the numbers had changed

While writing this post we repeated the same actions on the same machine, three rounds each. In every round we ran each action 50 times on Windows and 500 times on Linux. The table shows the average of the three rounds. This time Linux was measured in WSL on the same machine, not in the container we used back then.

| Each action | Windows at the time | Windows now | Linux now |
|---|---:|---:|---:|
| Run an empty cmd from PowerShell | 65 ms | about 10 ms | not measured |
| Run `/usr/bin/true` in Git Bash | 124 ms | about 15 ms | about 0.4 ms |
| Capture output through a subshell in Git Bash | 97 ms | about 9 ms | about 0.2 ms |
| Start a new bash in Git Bash | 178 ms | about 20 ms | about 1.4 ms |

Windows became roughly 6 times to 10 times faster. In between, both the operating system and the machine's firmware were updated, and the machine was restarted. We did not isolate these changes, so we do not know which one was responsible, and it may have been something else. Real-time antivirus protection was on during the first measurement and is on now. We did not establish how much it contributes.

An empty command is still about 40 times slower than in WSL. We did not rerun the whole test group or repeat the container comparison, so we cannot estimate how much time the move would save today.

## What only applies here

* Every number comes from one Windows computer. The time to create a process depends on versions, antivirus settings and load.
* The 350 times figure is the gap for an empty command. The 86 times figure is the gap for that one group of tests. If your tests mostly compute or wait on the network, a move like this will not have the same effect.
* We did not fully break down why the time grew to five hours within two days. In the records, other work was running during a slower run, but we cannot conclude that it was the cause. The cost of creating processes does not by itself explain the growth over those two days.
* The disk comparison was one run each, and only used the shorter group of tests. It shows only that changing disks did not clearly help. It is not enough to compare the two disks.

The order of work is the part worth taking away. Measure where the time goes first, then decide what to change. If you also run shell tests on Windows, start with the line below and look at your own number. The loop runs 26 times, so divide the total time by that count to get the cost of each call.

```bash
time for i in {a..z}; do /usr/bin/true; done
```

## How models were involved

Generative models assisted with the original investigation, the move and this post. A model from one vendor drafted the post, and a model from another vendor then reviewed it. The numbers were checked against the working records from the time and against the new measurements. Nobody outside has recalculated them. The original raw timing files were not kept, so the older numbers rest on those working records. The publisher is responsible for the content.
