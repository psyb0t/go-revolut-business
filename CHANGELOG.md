# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.10.1, 2026-12-29

- Add the Direct Debits endpoints. `Client` and `ClientWithResponses` gain `GetDirectDebits`, `GetDirectDebit`, `ActivateDirectDebit`, `PauseDirectDebit`, `CancelDirectDebit` and `CancelDirectDebitCollection`, with `WithResponse` variants such as `GetDirectDebitsWithResponse` and `PauseDirectDebitWithResponse`.
- Add the request builders `NewGetDirectDebitsRequest`, `NewGetDirectDebitRequest`, `NewActivateDirectDebitRequest`, `NewPauseDirectDebitRequest`, `NewCancelDirectDebitRequest` and `NewCancelDirectDebitCollectionRequest`, and the matching `Parse...Response` functions such as `ParseGetDirectDebitsResponse`.
- Add the response types `GetDirectDebitsResponse`, `GetDirectDebitResponse`, `ActivateDirectDebitResponse`, `PauseDirectDebitResponse`, `CancelDirectDebitResponse` and `CancelDirectDebitCollectionResponse`, their per-status header types, and the params types `GetDirectDebitsParams`, `ActivateDirectDebitParams`, `PauseDirectDebitParams`, `CancelDirectDebitParams` and `CancelDirectDebitCollectionParams`.
- Add the model types `DirectDebits`, `DirectDebitSummary`, `DirectDebitDetails`, `DirectDebitAmount`, `DirectDebitCollection`, `DirectDebitCollectionState`, `DirectDebitCreditor`, `DirectDebitSchedule`, `DirectDebitStatus` and `DirectDebitType`.
- Add the enum `DirectDebitFrequency` with the constants `DirectDebitFrequencyOneOff` and `DirectDebitFrequencyRecurring`, and a `Valid` method.
- Add 6 new methods to `ClientInterface` and 6 to `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add them to keep compiling.
- No existing exported identifiers were removed or changed.

## v0.10.0, 2026-12-22

- Add the Bills endpoints. `Client` and `ClientWithResponses` gain `GetBills`, `GetBill`, `CreateBill`, `DeleteBill`, `SubmitBill`, `UnsubmitBill`, `CancelBill`, `SettleBill` and `LinkBillPayments`, with `WithBody` and `WithResponse` variants such as `CreateBillWithBody` and `GetBillsWithResponse`.
- Add the request and response types `CreateBillRequest`, `CreateBillJSONRequestBody`, `LinkBillPaymentsRequest`, `LinkBillPaymentsJSONRequestBody`, `CreateBillResponse`, `GetBillResponse`, `GetBillsResponse`, `DeleteBillResponse`, `SubmitBillResponse`, `UnsubmitBillResponse`, `CancelBillResponse`, `SettleBillResponse` and `LinkBillPaymentsResponse`, plus the params types `GetBillsParams`, `CreateBillParams`, `SubmitBillParams`, `UnsubmitBillParams`, `CancelBillParams`, `SettleBillParams` and `LinkBillPaymentsParams`.
- Add the bill model types `Bill`, `BillDetails`, `BillLineItem`, `BillMoney`, `BillCategory`, `BillCreator`, `BillRecipient`, `BillSupplier`, `BillTaxRate`, `BillState` and `BillStateFilter`.
- Add the enums `BillPaymentMethodType`, `BillPaymentReferenceType`, `CreateBillRequestLineItemsMode`, `CreateBillRequestRecipientType`, `LinkBillPaymentsRequestPaymentsType`, `GetBillsParamsSort` and `GetBillsParamsOrder`, with `Valid` methods.
- Add the shared types `CreatedResponse`, `ForbiddenBillsRead` and `ForbiddenBillsWrite`.
- Add 11 new methods to `ClientInterface` and 11 to `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add them to keep compiling.
- No existing exported identifiers were removed or changed.

## v0.9.0, 2026-12-22

- Add the account management endpoints. `Client` and `ClientWithResponses` gain `CreateAccount`, `RenameAccount`, `SetDefaultAccount`, `EnableAccount`, `DisableAccount` and `CloseAccount`, with `WithBody` and `WithResponse` variants such as `CreateAccountWithBody` and `RenameAccountWithResponse`.
- Add the request and response types `CreateAccountRequest`, `CreateAccountParams`, `CreateAccountJSONRequestBody`, `RenameAccountRequest`, `RenameAccountJSONRequestBody`, `CreateAccountResponse`, `RenameAccountResponse`, `SetDefaultAccountResponse`, `EnableAccountResponse`, `DisableAccountResponse` and `CloseAccountResponse`, plus the error types `ForbiddenAccountsRead` and `ForbiddenAccountsWrite`.
- Add the fields `Account.BlockedBalance`, `Account.Closed`, `Account.CurrentBalance`, `Account.Default` and `Account.Restricted`.
- Change `GetAccounts`, `GetAccountsWithResponse` and `NewGetAccountsRequest` to take a new `*GetAccountsParams` argument, which filters accounts by type. Pass `nil` to keep the old behavior.
- Remove the types `AccountAccountType` and `AccountState`, their constants and `Valid` methods. `Account.AccountType` and `Account.State` are now `string`.
- Remove the type `CurrencyItem`.
- Add `JSON400`, `JSON401`, `JSON403` and `JSON429` fields (with `GetJSON...` and `Headers...` companions) to `GetAccountsResponse`, and `JSON401`, `JSON403`, `JSON404` and `JSON429` to `GetAccountResponse`. A 401 body now decodes into `JSON401` instead of `JSONDefault`. Add `JSON504` to `GetTransactionsResponse`.
- Add 9 new methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add them to keep compiling.
- Update `README.md`, the agent skill and the tests to call `GetAccountsWithResponse(ctx, nil)` and to read 401 errors from `JSON401`.

## v0.8.1, 2026-12-18

- Add the type `PaymentScheme` (an alias for `string`) and the optional field `TransactionPaymentRequest.PaymentScheme`. Set it to `sepa_instant` or `sepa` to choose how a SEPA transfer is routed. Revolut returns error `108832` if the transfer is not a SEPA transfer.
- Update doc comments on the transfer quote request type to say it excludes `payment_scheme`, so the quoted delivery time can differ when you set a scheme.
- Add supplier guide links to several doc comments.
- No existing exported identifiers were removed or changed.

## v0.8.0, 2026-12-15

- Add the Statements endpoints. `Client` and `ClientWithResponses` gain `CreateAccountStatement`, `CreateTransactionsStatement`, `CreateSingleTransactionStatement`, `GetStatement` and `GetStatementContent`, with `WithBody` and `WithResponse` variants such as `CreateAccountStatementWithBody` and `GetStatementContentWithResponse`.
- Add the request and response types `CreateAccountStatementRequest`, `CreateTransactionsStatementRequest`, `CreateSingleTransactionStatementRequest`, `StatementCreationResponse`, `Statement`, `StatementCreatedAt`, `StatementPeriodFrom` and `StatementPeriodTo`, plus the params types `CreateAccountStatementParams`, `CreateTransactionsStatementParams` and `CreateSingleTransactionStatementParams`.
- Add the enums `CreateTransactionsStatementRequestFormat`, `CreateTransactionsStatementRequestFilterDirection`, `CreateTransactionsStatementRequestFilterExpenseState` and `CreateTransactionsStatementRequestFilterTransactionState`, with `Valid` methods.
- Add the shared types `IdempotencyKey` and `ExternalActionId`, and the error types `ForbiddenStatementsRead`, `ForbiddenStatementsWrite`, `ConflictIdempotencyKeyInUse` and `UnprocessableContentStatementsBadState`.
- Add 8 new methods to `ClientInterface` and 8 to `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add them to keep compiling.
- No existing exported identifiers were removed.

## v0.7.0, 2026-12-11

- Remove the types `CardInvitationSpendingPeriod`, `CardMerchantControls`, `CardSpendingPeriod`, `CounterpartyError`, `CounterpartyErrorParams` and `UnprocessableEntityAnalyticsNotEnabled`. Use the new `UnprocessableContentAnalyticsNotEnabled` and `UnprocessableContentCounterparty` instead.
- Change `GetCardInvitationsResponse.JSON200` and `GetJSON200` from `*[]CardInvitationsResponse` to `*CardInvitationsResponse`.
- Change `GetCardsParams.CreatedAfter` and `CreatedBefore`, `GetFailedWebhookEventsParams.CreatedBefore`, and `GetTransactionsParams.From` and `To` from `*time.Time` or `*string` to union structs. The new types `GetCardsParamsCreatedAfter0`, `GetCardsParamsCreatedAfter1`, `GetCardsParamsCreatedBefore0`, `GetCardsParamsCreatedBefore1`, `GetFailedWebhookEventsParamsCreatedBefore0`, `GetFailedWebhookEventsParamsCreatedBefore1`, `GetTransactionsParamsFrom0`, `GetTransactionsParamsFrom1`, `GetTransactionsParamsTo0` and `GetTransactionsParamsTo1` hold the variants.
- Change `MccControls` in `UpdateCardJSONBody`, `UpdateCardJSONRequestBody`, `UpdateCardInvitationJSONBody` and `UpdateCardInvitationJSONRequestBody` from `*MccControlsSchema` to `*NullableMccControlsSchema`.
- Change `CounterpartyError.Params` to an anonymous struct with a `CounterpartyId` field.
- Add the constant `UpdateDraftPaymentRequestChargeBearerLessThannil` with value `"<nil>"`, which `Valid` accepts. It comes from the upstream spec.
- Change generated doc comments from `Example:` to `Examples:`.
- Require Go 1.26.12 in `go.mod`, which fixes three `net/http` vulnerabilities (GO-2026-7049, GO-2026-7051, GO-2026-7052) reported by govulncheck. Update the development image to the same Go version.

## v0.6.0, 2026-12-09

- Add the Suppliers endpoints. `Client` and `ClientWithResponses` gain `GetSuppliers`, `GetSupplier`, `CreateSupplier`, `UpdateSupplier`, `ArchiveSupplier`, `SearchSuppliers`, `ReplaceSupplierRecipients` and `GetSupplierConfiguration`, with `WithBody` and `WithResponse` variants such as `CreateSupplierWithBody` and `GetSuppliersWithResponse`.
- Add the supporting types `SupplierResponse`, `SupplierListResponse`, `SupplierListItem`, `SupplierMember`, `SupplierRecipient`, `SupplierRecipientReference`, `SupplierIntegration`, `SupplierConfigurationResponse`, `CreateSupplierRequest`, `UpdateSupplierRequest`, `SearchSuppliersRequest`, `ReplaceSupplierRecipientsRequest` and `GetSuppliersParams`.
- Add the enums `SupplierState` and `SupplierRecipientType`, with `Valid` methods, and `GetSuppliersParamsRecipientType`. Add the error types `ForbiddenSuppliersRead` and `ForbiddenSuppliersWrite`.
- Add the 13 new methods to `ClientInterface` and 13 to `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add them to keep compiling.
- Remove `AnalyticsLimit`. The `Limit` field in `AnalyticsIncomeBreakdownSearchRequest` and `AnalyticsSpendingBreakdownSearchRequest` now has type `*Limit`.
- Add the type `CurrencyItem` (a string). `CounterpartyCountry.Currencies` is now `[]CurrencyItem`.
- Add `Example: GBP` to the doc comments for `Currency` fields.

## v0.5.0, 2026-12-03

- Remove the error types `ErrorWithId`, `ErrorWithStatus`, `ErrorUnauthorized`, `ErrorUnprocessableEntity`, `AnalyticsBadRequest`, `AnalyticsNotEnabled` and `AnalyticsRateLimited`. `Unauthorized` and `UnexpectedError` are now aliases of `Error`, and `BadRequestAnalytics`, `UnauthorizedV2`, `UnexpectedErrorV2` and `UnprocessableEntityAnalyticsNotEnabled` are aliases of `ErrorV2`.
- Change the `JSON401`, `JSON400` and `JSONDefault` fields (and their `GetJSON...` methods) on many response types. `SearchCashflowResponse`, `SearchIncomeResponse`, `SearchIncomeBreakdownResponse` and `SearchSpendingBreakdownResponse` now use `*UnauthorizedV2` and `*UnexpectedErrorV2`. `ValidateAccountNameResponse2` now uses `*Error` for 400 and 401.
- Add `Error.ErrorId`, `CounterpartyError.ErrorId`, `ErrorUnprocessableEntity.ErrorId` and `ErrorWithStatus.ErrorId`.
- Change `PageToken` and `PageTokenParameter` from `[]byte` to `string`. The `PageToken` fields in `GetAccountingCategoriesParams`, `GetDepartmentsParams`, `GetLabelGroupsParams`, `GetLabelsParams` and `GetTaxRatesParams` now hold a string. The `NextPageToken` field in the `JSON200` bodies of `GetAccountingCategoriesResponse`, `GetLabelGroupsResponse`, `GetLabelsResponse` and `GetTaxRatesResponse` now has the new type `NextPageToken` (a string).
- Add response header support. Each response type, such as `AddCounterpartyResponse` and `CreateCardResponse`, gains `Headers200`, `Headers400` and similar fields, with types such as `AddCounterpartyResponse200Headers`.
- Update the doc comments for `PageToken` to say pagination continues while `next_page_token` is present, even on an empty page.
- Code that reads the removed or retyped error and page token types must change.

## v0.4.0, 2026-11-27

- Add the Revolut Analytics endpoints. `Client` and `ClientWithResponses` gain `SearchCashflow`, `SearchIncome`, `SearchIncomeBreakdown`, `SearchSpending`, `SearchSpendingBreakdown`, `SearchTotalWealth` and `SearchTotalWealthBreakdown`. Each has a `WithBody` variant, and the `WithResponse` forms are `SearchCashflowWithResponse`, `SearchCashflowWithBodyWithResponse` and the matching names for the other operations.
- Add the request and response types for these calls, such as `AnalyticsCashflowSearchRequest`, `AnalyticsCashflowResponse`, `AnalyticsIncomeSearchRequest`, `AnalyticsIncomeBreakdownSearchRequest`, `AnalyticsSpendingBreakdownSearchRequest` and `AnalyticsMoney`, plus the `Analytics...` enums with their `Valid` methods (for example `AnalyticsAggregationCycle` and `AnalyticsAssetGroup`).
- Add the 14 new methods to `ClientInterface` and `ClientWithResponsesInterface`. Code that implements or mocks these interfaces must add the methods to keep compiling.
- No existing exported identifiers were removed or changed.

## v0.3.0, 2026-11-24

- Add `GetCardsParams.CreatedAfter`, an optional `*time.Time` sent as the `created_after` query parameter on `GetCards`.
- Change `GetCardsResponse.JSON400` and `GetCardsResponse.GetJSON400` from `*Error` to `*ErrorWithId`. `ParseGetCardsResponse` now decodes a 400 body into `ErrorWithId`.

## v0.2.0, 2026-11-21

- Regenerated `client.gen.go`. `NewGetCardInvitationsRequest` now encodes the `state` query parameter of `GetCardInvitationsParams` with explode enabled, so a list of states is sent as repeated `state=...` pairs instead of one comma separated value.
- No exported identifiers were added, removed or changed. Signatures such as `GetCardInvitations` keep their shape, but the request URL differs for callers that pass more than one state.

## v0.1.7, 2026-11-19

- Regenerated `client.gen.go` from the current Revolut Business spec. Only doc comments changed: the links in `SuspendTeamMember` and `UnsuspendTeamMember` (and their `WithResponse` variants, on `ClientInterface`, `Client`, `ClientWithResponsesInterface` and `ClientWithResponses`) now point to the `#unsuspend-team-member` and `#suspend-team-member` anchors.
- No exported identifiers were added, removed or changed.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.11. Go 1.26.10 has a `net/http` vulnerability (GO-2026-6859) that govulncheck flagged, and 1.26.11 fixes it.
- Moved the development image in `Dockerfile.dev` to `golang:1.26.11-trixie` and updated the Go version in the setup reference to match.

## v0.1.6, 2026-11-10

- Regenerated `client.gen.go` from the current Revolut Business spec. The doc comments on `ClientInterface`, `Client` and `ClientWithResponses` methods now include a "Required API key permissions" section that lists the mapped scope for each endpoint, for example `counterparties:write` on `ValidateAccountName`.
- No exported identifiers were added, removed or changed. Method signatures such as `GetAccountsWithResponse(ctx)` keep their shape.
- The upstream spec now lists the `Authorization`, `Revolut-Api-Timestamp` and `Revolut-Api-Signature` headers as parameters on every path. `scripts/patch-spec.sh` removes them from the patched spec, so the generated params types do not gain required header fields. Set those headers with a request editor, as before.
- `scripts/patch-spec.sh` also drops a path-level `parameters:` block when nothing else is left in it, and its log line reports `removed_header_parameters`.

## v0.1.5, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.4, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- Added the `go-revolut-business` agent skill. It installs with `claude plugin install go-revolut-business@psyb0t` in Claude Code, `codex plugin add go-revolut-business@psyb0t` in Codex and `openclaw skills install @psyb0t/go-revolut-business` from ClawHub.

## v0.1.0, 2026-10-16

- Added `revolut`, a REST client generated with oapi-codegen from Revolut's Business API OpenAPI document (spec version 1.0, OpenAPI 3.0.1, revolut-openapi commit 6f0da32 of 2026-09-29).
- `make generate` downloads the current spec from the revolut-openapi repository, patches the parts oapi-codegen cannot load, and regenerates the client. The spec is not committed.
