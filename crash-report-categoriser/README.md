# Assignment: Crash Report Categoriser

## 1. Problem statement

Whenever a mobile app crashes or encounters an error that it catches, it sends a report. An app may generate thousands of such reports every week, even though most originate from a few dozen underlying issues in its code.

Your task is to build a program that groups related crash reports into issues, tracks those issues across weekly datasets, and presents them in order of importance so developers can prioritise their work.

## 2. Understanding the input

### Report

A report represents a single crash or caught error from a device. For example:

```text
=== report r_166d8905 ===
time: 2026-11-02T09:23:00Z
release: 4.1.0
user: u_93961
device: Pixel 8 (Android 15)
crashed: yes

java.lang.IllegalArgumentException: Cannot round NaN value.
    at kotlin.math.MathKt__MathJVMKt.roundToInt(MathJVM.kt:1166)
    at com.driftwood.journal.insights.MoodChart.drawAverage(MoodChart.kt:102)
    at com.driftwood.journal.insights.MoodChart.onDraw(MoodChart.kt:61)
    at android.view.Choreographer.doFrame(Choreographer.java:1207)
    at android.os.Looper.loop(Looper.java:289)
    at android.app.ActivityThread.main(ActivityThread.java:8162)
```

- `user` is an anonymous user ID and may be missing.
- `crashed: no` means the app caught the error and continued running.
- A valid report must contain the `=== report <ID> ===` header, `time`, `release`, `device`, `crashed`, and a stack trace.
- A valid report whose ID has already been read, either in the current file or an earlier file, is a duplicate.

### Issue

An issue represents an underlying mistake in the app's code. Multiple reports may originate from the same issue even when their stack traces differ. Line numbers may change between releases, code may move or be renamed, error messages may contain changing values, and the underlying error may be wrapped inside other exceptions.

Determining which reports belong to the same issue is the core challenge of this assignment.

## 3. Sample dataset

[Download the sample dataset (ZIP)](./sample-data.zip)

The ZIP contains:

| File | Description |
| --- | --- |
| `reports-week1.txt` to `reports-week4.txt` | Four weeks of reports, one file per week. The reports intentionally contain messy input. |
| `labelled-sample.txt` | 500 reports from week 1 with an additional `issue_id` field identifying the underlying issue, which you can use to evaluate your grouping. |

Your solution must work with any input following the specified report format, not just the provided dataset.

## 4. Functional requirements

1. **Ingest and categorise reports:** Read a weekly file and group its valid, non-duplicate reports into issues.
2. **Maintain state:** Remember previously processed files. Each new file must add reports to existing or new issues and update the status of every issue. State must be maintained across file imports within the same session. Preserving state across application restarts is optional and will be considered a plus.
3. **Handle invalid inputs and duplicates:** Exclude invalid and duplicate reports from all issues. Handle messy input without crashing.
4. **Reset:** Provide a way to clear the state and start processing files from scratch.

### Issue status

After processing each weekly file, assign every issue one of the following statuses:

| Status | Definition |
| --- | --- |
| `new` | Has reports in the current file but no earlier file. |
| `ongoing` | Has reports in both the current and previous files. |
| `back` | Has reports in the current file and an earlier file, but not the previous file. |
| `quiet` | Has reports in an earlier file but not the current file. |

## 5. Expected output

You may use any programming language and build a CLI, web application, mobile application or any other interface of your choice. After processing each file, your program must display:

### Issue list

Display issues in order of importance, with the issues hurting the most people right now ranked first. You decide how to measure importance.

For each issue, provide:

- A unique, stable issue ID that never changes.
- A meaningful title that a developer can recognise.
- Current status.
- Number of reports and users. Reports without a user ID should contribute only to the report count.
- First and last report timestamps.
- Affected releases.
- An example stack trace.
- A way to view all reports associated with the issue.

Issue-level statistics, including report and user counts, affected releases, and first and last report timestamps, must be cumulative across all processed files. Issue status must reflect the latest processed file.

### File processing summary

Display the number of reports added to issues, duplicate reports, and invalid reports for the file just processed.

## 6. Example: Issue tracking across weeks

The following simplified example shows reports from four weekly files. A and B represent two different underlying issues.

| File | Report ID | Error and app code location | Issue |
| --- | --- | --- | --- |
| Week 1 | r_01 | `IllegalArgumentException: Cannot round NaN value.` at `MoodChart.drawAverage(MoodChart.kt:102)` | A |
| Week 2 | r_02 | `IllegalArgumentException: Cannot round NaN value.` at `MoodChart.drawAverage(MoodChart.kt:102)` | A |
| Week 2 | r_03 | `SocketTimeoutException: timeout` at `SyncClient.push(SyncClient.kt:88)` | B |
| Week 3 | r_04 | `SocketTimeoutException: timeout` at `SyncClient.push(SyncClient.kt:88)` | B |
| Week 4 | r_05 | `IllegalArgumentException: Cannot round NaN value.` at `MoodChart.drawAverage(MoodChart.kt:102)` | A |

Expected statuses after each file:

| Issue | Week 1 | Week 2 | Week 3 | Week 4 |
| --- | --- | --- | --- | --- |
| A: NaN in the mood chart | new | ongoing | quiet | back |
| B: sync timeout | — | new | ongoing | quiet |

## 7. Grading criteria

We will follow your README to run your program on the supplied dataset. After a reset, we will run it on our internal datasets from other apps. Your program must be able to read every file without crashing.

Submissions will be evaluated on the following criteria, in descending order of weight:

1. **Grouping accuracy:** Keeping reports from the same issue together and different issues apart, on both the supplied and internal datasets.
2. **Issue identity and lifecycle:** Maintaining stable issue IDs and assigning correct statuses after each file.
3. **Completeness and correctness:** Providing all required output accurately.
4. **Prioritisation:** Ranking the issues hurting the most people highest, according to your chosen measure.
5. **Design reasoning:** Quality of the decisions and evidence documented in `DESIGN.md`.
6. **Tests:** Whether your tests substantiate your claims.
7. **Code quality:** Clarity, structure and readability of your implementation.

## 8. Submission guidelines

Submit a link to a public GitHub repository, including the complete commit history and the following deliverables:

### Source code and tests

Include your complete implementation and tests.

### DESIGN.md

In two pages or less, answer the following questions. For each, explain what you chose, what you rejected and why, and what evidence supports your decision.

1. **Same issue:** How does your program decide that two reports originate from the same issue?
2. **Importance:** How do you measure which issues hurt the most people right now?
3. **Identity:** When a new release moves or renames code, how do its reports find their existing issue?
4. **Scale:** What breaks first if the number of reports grows by a factor of 1,000?

### README.md

Provide instructions on how to install, build and run your program on the weekly files in order, the operating system used, how you used AI tools, and any assumptions made. Assume the reviewer does not already have your development environment configured.

### Screen recording

Include a short screen recording (a few minutes) demonstrating your program processing at least two weekly files consecutively, showing the issues and statuses after each file and the details of one issue.

Submit your public repository link using the submission instructions shared with you by the hiring team.
