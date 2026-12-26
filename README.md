# Leave Requests

A UiPath robot that reads leave requests from an Excel sheet, decides each one, records every result in a results workbook, and sends HR one summary email at the end of the run.

It is built on the Robotic Enterprise Framework (REFramework) in UiPath Studio, with VB expressions and Windows compatibility. One row in the sheet is one transaction.

## How a request is decided

| Status | When | NewBalance |
|---|---|---|
| `Approved` | Days is not more than Balance | Balance - Days |
| `Rejected: not enough balance` | Days is more than Balance | Empty |
| `Needs fixing: ...` | Days is missing, or is 0 or less | Empty |

`Needs fixing` is a business exception. The request was filled in wrongly, so it is not retried.

If an unplanned error happens twice on the same request, its status is `Failed: ` and the reason.

With the sample sheet, the result is 7 Approved, 3 Rejected and 2 Needs fixing.

## Before you run it

1. In Orchestrator, create a **Credential** asset named `LeaveRequests_Email` in the folder `Sprints`. The username is the sender's email address. For Gmail, the password is an app password. No password is stored in this project.
2. Open `Data/Config.json` and check these settings:

| Setting | Meaning |
|---|---|
| `InputPath`, `SheetName` | The workbook and sheet with the requests |
| `OutputPath` | The results workbook |
| `EmailTo`, `EmailSubject` | Who gets the summary, and its subject |
| `SmtpServer`, `SmtpPort` | The mail server |
| `EmailCredentialAsset`, `OrchestratorFolder` | The credential asset and its folder |

3. Close the results workbook if it is open in Excel.

## How to run it

Open the project in UiPath Studio, connect to Orchestrator, and run `Main.xaml`. The results are in `Data/Output/LeaveResults.xlsx`. Each run replaces the results of the run before it.

## What happens in a run

1. **Initialization** loads the settings.
2. **Get Transaction Data** copies the input to the results workbook and reads the sheet once, then takes one row at a time.
3. **Process Transaction** decides the request and writes its result before the next one starts. A run that stops halfway keeps every finished result.
4. **End Process** sends the summary email. The counts are read from the saved results workbook.

| Workflow | What it does |
|---|---|
| `DecideLeaveRequest.xaml` | Decides one request from its Days and Balance |
| `RecordResult.xaml` | Writes Status and NewBalance to the request's row |
| `SendSummaryEmail.xaml` | Counts the results and sends the email with the workbook attached |

## Errors

- An unplanned error on a request is retried once (`MaxRetryNumber` = 1). If the retry fails too, the robot moves to the next request.
- If two requests in a row fail, the robot stops. The framework counts failed tries, not failed requests, so `MaxConsecutiveSystemExceptions` is 4: two requests, two tries each. A success or a business exception sets the count back to 0.
- A `Failed` result is logged as an error, a request that needs fixing as a warning, and every other result as information.
- If a result cannot be written after the retries, the error is logged and the robot carries on with the next request. The summary email is still sent, and then the run ends as failed.
- The run ends as failed when the robot stops, when the sheet cannot be read, when a result cannot be written, or when the email cannot be sent. The reason is in the log.

## Test

`Tests/DecideLeaveRequest_RuleTest.xaml` is a data-driven test of the decision rule. Its six rows include Days equal to Balance and Days one more than Balance. Run it from the Test Explorer panel in Studio.

## Tested runs

| Run | How it was tested | Result |
|---|---|---|
| Sample sheet | `Data/LeaveRequests.xlsx` as it is | 7 Approved, 3 Rejected, 2 Needs fixing |
| Two requests in a row fail | `abc` as Days for L-02 and L-03 | Each is tried twice, the robot stops, and the run ends as failed |
| Email cannot be sent | A mail server name that does not exist | All 12 results are saved, the error is logged, and the run ends as failed |
| Sheet cannot be read | An input path that does not exist | The error is logged, no email is sent, and the run ends as failed |
| A result cannot be written | A results path that does not exist, for L-03 only | The other 11 results are saved, the error is logged, and the run ends as failed |

## Known limits

- Days must be a whole number. Text such as `abc`, or half a day, is treated as an unplanned error.
- Each row uses its own Balance. Two requests from the same employee are not added together.
- `NewBalance` must be the column right after `Status`. The robot finds `Status` from the headers of the sheet.
- LeaveType is for information only. It does not change the decision.
