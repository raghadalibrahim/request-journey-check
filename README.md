# Client File Readiness Check

Check a client handoff before starting design work. One n8n form reviews a logo, a cover image and a PDF brief, then tells the submitter which files to replace and why.

For example, a 1200 × 600 cover meets the width requirement but falls 30 pixels short on height. The report shows both dimensions so the client can export a suitable replacement.

## Workflow screenshot

![Client File Readiness Check Workflow](1.png)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## Default requirements

| Asset | Field name | Formats | Minimum pixels | Maximum file size |
| --- | --- | --- | --- | --- |
| Logo | logo | PNG, JPEG | 800 × 800 | 4 MiB |
| Cover image | cover | PNG, JPEG | 1200 × 630 | 4 MiB |
| Content brief | brief | PDF | N/A | 4 MiB |

The project name is required. Each upload field accepts one file. The form allows omissions so the report can list missing items together. The default rules require all three files for a ready result.

## Setup

1. Import [workflow.json](workflow.json) into n8n. Keep it inactive during setup.
2. Open **Check File Requirements** and compare the rules with the client agreement. Match each rule key to a field name in **Client File Intake**. Keep at least one required item. Each size limit must be positive and no greater than 4 MiB.
3. Run the test form with fictional project details and sample files. Check the results below.
4. **Enable Basic Auth** on Client File Intake and select a project-specific credential before sharing the production form. The export has no authentication configured. Use HTTPS and review [upload safeguards](SECURITY.md).
5. After a successful test, publish the workflow if needed. Collect approved deliverables in a separate project workspace.

## How it works

The Code node checks upload metadata and actual byte length, compares filename extensions with file signatures, and reads image dimensions from PNG or JPEG headers. For PDFs, it looks for a version header and expected end markers. The final form page displays a separate result for each item.

| Result | Example | Action |
| --- | --- | --- |
| ready | All three files pass | Review design quality and brief contents. |
| blocked | Missing PDF, undersized cover or mismatched extension | Replace missing or invalid assets and resubmit the set. |
| review | Upload metadata exists but the file cannot be read | Retry and check binary storage if the issue persists. |
| invalid_submission | Blank project name | Supply a project name. |
| configuration_error | A rule key does not match a submitted field | Check field names and rule settings. |

## Limits and testing

These checks do not fully decode images, inspect PDF pages, detect malware or verify branding. The workflow does not archive files or send notifications. No AI service is required.

Local tests use sample file buffers and simulated n8n inputs. Verify the live form, access controls and upload limits after import.

[Project summary](PROJECT_SUMMARY.md) · [MIT license](LICENSE)
