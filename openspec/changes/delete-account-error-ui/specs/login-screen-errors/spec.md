# Spec Delta: login-screen-errors

## ADDED Requirements

### Requirement: Delete-account failure emits a dedicated response type
When `LogInController.DeleteAccountAsync` catches an exception during account data cleanup or Unity Authentication account deletion, it SHALL invoke `OnLoginRespond` with `ResponseType.DeleteFailed`.

#### Scenario: Delete account fails while offline
- **WHEN** `DeleteAccountAsync` throws during `BeforeAccountDelete` or `AuthenticationService.Instance.DeleteAccountAsync`
- **THEN** `OnLoginRespond` is invoked with `ResponseType.DeleteFailed`
- **AND** the loading blocker is cleared in `finally`

### Requirement: Signed-state errors route only to the active sub-view
`LogInView.SetStatus` SHALL display `Signed`-state error text only on `_confirmStatusLbl` while `_confirmContent` is active, and only on `_guestStatusLbl` while `_guestContent` is active and `_confirmContent` is closed.

#### Scenario: Delete failure shows on confirmation label without leaking to guest card
- **WHEN** the view is in `LoginViewState.Signed` with `_confirmContent` active and `ResponseType.DeleteFailed` arrives
- **THEN** `_confirmStatusLbl` displays the formatted error and becomes active
- **AND** `_guestStatusLbl` remains empty and inactive

#### Scenario: Stale errors clear on navigation and retry
- **WHEN** the player toggles `_confirmContent` or clicks `_sureBtn` or `_guestBtn`
- **THEN** `ClearStatus` empties and hides all optional status labels

### Requirement: Optional host response formatter
`LogInView.Init` SHALL accept an optional `Func<ResponseType, string> formatResponse = null` delegate and fall back to readable English messages when the delegate is `null` or returns an empty string.

#### Scenario: Host supplies localized response messages
- **WHEN** `LogInView.Init` receives a `formatResponse` delegate returning a non-empty string for a `ResponseType`
- **THEN** `LogInView` displays the returned string instead of the built-in English fallback
