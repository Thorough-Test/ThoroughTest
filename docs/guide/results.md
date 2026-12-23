---
summary: What the verdict, the score, warnings and missing functions mean.
---

# Reading results

Every finished run gets a page with its own link, showing the executor's name and version, the results and the console output.

## Verdicts

The tag next to the executor's name tells you how much to trust the page.

| Verdict | What happened |
| --- | --- |
| **Verified** | The server checked the run and everything passed. |
| **Sub-optimal** | The server checks passed, but something else was running. A few results could be off, so try a fresh server. |
| **Tampered** | The game or the script was changed during the run. The test still finishes, but the results may not be correct. |
| **Spoofed** | The results were faked or changed. Don't trust the score. |

### Server checks

Every full run is checked before it's saved. Hover the verdict to see how many checks passed and which ones failed.

| Check | What it means |
| --- | --- |
| **Known TT version** | The run used a version of TT that's still supported. |
| **Report signed by that version** | The report came from that version of TT and wasn't edited. |
| **Report has every test** | No tests were removed or added. Skipped and timed out tests still count. |
| **Report is valid** | The results in it are ones TT can give. |
| **Score matches the results** | The score is what the results add up to. |
| **Passing tests match what the server saw** | Tests that have to reach the server (like `fireclickdetector`) did. |
| **Ran long enough** | The run wasn't too short to be real. |
| **Run time matches the server's** | The run took as long as it says it did. |
| **Script found no tampering** | Nothing changed TT during the run. |

### Flagged executors

If an executor was flagged for reversing TT, all of its results show this warning at the top (old ones too):

```
This executor has reversed TT to achieve this score.
```

TT staff decide which executors are flagged. Don't trust the score on a flagged result.

## Test results

Every test ends up as one of these.

| Result | Meaning | Counts against the score |
| --- | --- | --- |
| **Passed** | The function does its job. | No |
| **Failed** | The function exists but doesn't do its job. | Yes |
| **Missing** | The function doesn't exist. | Yes |
| **Skipped** | The test couldn't run because of something outside of the function. | No |

A test can pass and still have **warnings**. A warning means the function works, but not the way the standard prefers. Warnings never change the score.

Sometimes a test needs a second function, like `restorefunction` needing `hookfunction`. If that one is missing, the test is skipped or marked missing with a message saying why, so one missing function doesn't show up as fails in other tests.

If the second function exists but fails its own test, the test that needs it still fails. TT can't tell which of the two broke it, and skipping it would give an executor a higher score for being broken. The results point out the likely cause instead:

```
readfile and appendfile use writefile, which also failed, so that may be the cause
```

Fix that function first, then run again.

## The score

```
Score = Passed / (Passed + Failed + Missing)
```

The console also prints a second number that leaves missing functions out, so you can see how well the ones it does have work. If that one is high and the score is low, the executor is mostly missing functions.

## The console view

The terminal button on a result page shows the run exactly as it printed, timestamps included. This is the best thing to send a developer when something looks wrong.

## What's stored

TT doesn't store your IP, username or user ID. If a test prints something with your name or user ID in it, that part is removed before the results are saved.
