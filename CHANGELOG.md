# Changelog

## 1.1.1

- The README links the free [BillionVerify Email Checker](https://billionverify.com/email-checker): no sign-up, a live SMTP check on a single address, and unlimited runs of up to 1,000 addresses.

## 1.1.0

- New `ListFileJobsAsync(ListFileJobsOptions)` for `GET /v1/verify/file`: one page of file jobs, newest first, as `FileJobPage` with `FileJobListItem` items, `HasMore` and `NextCursor`.
- `GetFileJobStatusAsync` accepts `timeoutSeconds` of 0-90 (was 0-300). The server returns as soon as the job is completed, completed_with_warning, failed, cancelled or paused, with the same full status.
- `FileJobStatus` gains `FileName`.
- New `WebhookEvents.DomainSearchCompleted` and `WebhookEvents.DomainSearchBatchCompleted`.

## 1.0.0

First release. A client for every operation of the BillionVerify API:

- Verification: `VerifyAsync`, `VerifyBatchAsync` (up to 50 addresses), `CheckDisposableAsync`, `CheckDisposableViaQueryAsync`.
- File jobs: `UploadFileAsync`, `GetFileJobStatusAsync` (with long polling), `DownloadFileResultsAsync` (with filters), `ResumeJobAsync`, `WaitForFileJobAsync`.
- Account and webhooks: `GetCreditsAsync`, `CreateWebhookAsync`, `ListWebhooksAsync`, `DeleteWebhookAsync`, `WebhookSignature.Verify`.
- Domain search: `CreateDomainSearchAsync`, `GetDomainSearchAsync`, `WaitForDomainSearchAsync`, `CreateDomainSearchBatchAsync`, `ListDomainSearchBatchesAsync`, `GetDomainSearchBatchAsync`, `DownloadDomainSearchBatchResultsAsync`.
- `HealthCheckAsync`.
- Typed errors, retries on 429 / 500 / 502 / 503 with `Retry-After`, and result downloads that follow the storage redirect without sending the API key.
