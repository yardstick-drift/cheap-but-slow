# Our database restore steps took five review rounds. The rule was what needed to change

[Chinese original](restore-rule.md)

2026-12-24

## Summary

An upgrade manual contained a block of commands for restoring the database. It drops the whole database and then imports the backup taken before the upgrade. To prevent misuse, a list of conditions stands in front of the commands, and they only run when every condition holds. In each of the first three review rounds, the reviewer found a case where every condition held and the restore would still lose records. Each time we added conditions, going from 5 checks to 9 checks, and the gap was still there.

Then we saw what was wrong. The conditions were trying to prove that nothing had happened since the upgrade, and the records we had could not prove that. We switched to a question that is easier to answer: has the new version ever been started? If it has, or if we cannot tell, we do not restore the database. We only go back to the old program. The reviews in rounds four and five did not report the kind of gap found in the first three.

The simpler rule did not solve everything. Rounds four and five found other gaps, and one of them would also have lost records. The difference is that these gaps were specific. They could be closed, and they could be tested.

## What happened

The service sends records to an external system. Once the external system accepts a record, it cannot be taken back, and every record uses up a number that must never be repeated.

If the database is restored to the backup from before the upgrade, our side forgets everything that happened after the upgrade, while the external system still remembers. The numbers go backwards, and numbers already used are issued again. So the manual said from the start that once any record had been sent after the upgrade, restoring was not allowed.

The problem was how to know whether anything had been sent. The first approach was to save the state of all the numbers before the upgrade and query it again before restoring. The restore could go ahead only if the two copies were identical.

## Three rounds, one gap in three forms

The reviewer was a model from another vendor. After each round we made changes and sent the text back.

| Round | What was found | What we did |
|---|---|---|
| Round one | The external system had accepted a record, but the local write failed. The state of the numbers did not change, so the comparison still passed | Added a manual confirmation and a search for error messages in the log |
| Round two | If the program was killed before the write, not even an error message was left | Searched for the entry logged before sending instead, and checked the table again after stopping the service |
| Round three | Other actions sent to the external system had the same window, and our search did not cover them | Stopped, and added no more conditions |

All three cases have the same root. The program calls the external system first and then writes the result to its own database. There is a window between the two. If the program is interrupted at that moment, the external system has accepted the record, and our side may have no trace of it.

So "we found nothing locally" can mean two things. Either it did not happen, or it happened and was not recorded. Adding conditions only means looking in a few more places that may not have recorded it either.

## How we fixed it

The new rule is a single sentence. Once the new version has been started, whether or not it sent any records, we do not restore the database and only go back to the old program. Restoring is allowed only if something goes wrong before the new version is started for the first time, such as a failure while updating the tables, and the operator can confirm that the new version has not been started since this stop.

This rule needs evidence too, but the evidence is much easier to find.

* It is about our own machine. We do not have to guess what the external system received.
* When we read the system service log, we must first see the line for this particular stop. That only confirms where the check begins. We also have to confirm that no start was logged after it and that nobody started the new version in some other way.
* If something cannot be found or is uncertain, we treat the new version as started. If that turns out to be wrong, the cost is one option fewer for restoring. Nothing is deleted because of it.

Whether the new version has been started is checked by a person following the manual. The commands only take that person's confirmation and then check the remaining conditions. The table counts only the conditions written in the commands.

| Version | Conditions | What they check |
|---|---:|---|
| Original | 5 checks | Whether the state of the numbers changed, and whether the backup file has its completion mark |
| After round one | 7 checks | Also a manual confirmation and error messages |
| After round two | 9 checks | Also that the service has stopped, and the row count of a table |
| After the rule changed | 5 checks | Manual confirmation, the service has really stopped, the completion mark of the backup file, and the database name in its header |
| Final | 7 checks | Also that the time of this stop was recorded, and that the backup file was modified after it |

The final count is the same as after round one, so the count is not the point. The original conditions tried to infer what had happened outside. The final ones all check things we hold ourselves, and for each of them we can set up a case where it does not hold and test it. They still cannot prove that the backup will import successfully.

The rule has a cost. If the database itself breaks after the new version has started, the manual no longer offers an automatic restore. The service has to be stopped, and a person has to check the records one by one with the external system. Going back to the old program alone also assumes that the old program can read what the new version left in the database. That has to be tested separately and is not covered in this post.

## With the right rule, there were still gaps

Rounds four and five found several more problems, all of them in steps outside the rule.

**Picking up the previous backup.** The backup file was originally chosen by hand. If someone chose a backup left from the previous maintenance, the checks for completeness and database name would both pass. We changed the backup step to write down the location of the file, and the restore reads only that note.

Round five found that this was not enough. If the work was interrupted after the stop but before the location was written down, the note on the machine would be the one from the previous maintenance. The restore would then use the old backup and wipe out everything recorded between the two maintenance sessions. In the end, we delete the old notes before stopping the service, and the restore also checks that the backup is later than this stop.

**Another program still writes to the database.** Stopping the main service is not enough. Other programs that write can still start between the check and the restore. We now pause the one we know of before taking the backup and confirm that it is not running. If any other program writes, or if we cannot tell, the upgrade does not go ahead.

**The steps for going back assumed the upgrade had reached a certain point.** If it had failed earlier, following them would move away the only copy of the old version and then start the service anyway. The steps now look at the state of the directories first, and stop as soon as any step fails.

**"Not running" does not mean "stopped".** This one was found along the way in round three, and it is the easiest to copy by mistake. The first line below treats any failure of the query as a pass, so it also holds when the service name is mistyped or the state cannot be read. The second line requires the stop command to succeed and the state it reads to be exactly inactive.

```bash
! systemctl is-active --quiet "$UNIT"
sudo systemctl stop "$UNIT" && [ "$(systemctl is-active "$UNIT")" = "inactive" ]
```

## How we confirmed that the conditions really block

We wrote a test that takes the restore commands straight out of the manual and runs them. It tests the actual text, so when the manual changes, the test changes with it.

The restore commands have 14 cases. Only the case where every condition holds reaches the step that drops the database, and all the others stop. We then removed or broke the protections on purpose, in 8 runs with a different change each time. Every change made at least one case go from stopping to letting the restore through. When we changed the stop check back to the first line above, the case with the mistyped name did get through.

The steps for preparing the stop, pausing other programs and going back to the old program have another 61 checks. Those steps were broken on purpose in 14 runs, again with a different change each time, and at least one check failed in every run. One operation can count as several checks. A few of them only look at whether the manual mentions a manual step, which does not show that the step works.

These tests have clear limits. The tests of the restore commands use the real systemd, and the backup file was produced by the real mysqldump. The mysql command is a stand-in that only records whether the drop was called, so nothing was actually dropped and imported. In the other steps, the service and scheduling commands are stand-ins as well. The tests do not cover the human judgement of whether the new version has been started. So far the manual has not been used in a real upgrade.

## What only applies here

* This is one experience with one manual. It does not show that a rule should be changed after some number of review rounds.
* The new rule suits this service because what the external system accepts cannot be taken back, and a repeated number has serious consequences. If everything lives in your own database, restoring after the start may be a reasonable choice.
* Round one covered the whole set of changes, except a few files that were not sent, and the later rounds looked only at the corrections. The number of problems found in each round is therefore not comparable.
* The corrections after round five were not sent to the model from the other vendor again. A model from the same vendor as the author reviewed that part. It found another 4 findings that had to be fixed, and passed the text after the fixes.

If you are writing conditions like these, two questions are worth asking first. Can the records you have really prove what the conditions are meant to prove? If you have added conditions twice in a row for the same kind of case, is there another question that is easier to answer and could take its place?

## How models were involved

Generative models assisted with the changes to the manual, the tests and this post. A model from one vendor drafted the post, and a model from another vendor then reviewed it. The numbers of conditions were counted from the text of each version of the manual, and the numbers of cases were checked against the saved test output. Nobody outside has recalculated them. The publisher is responsible for the content.
