# Design

## Approach

- Append `DeleteFailed` at the end of `ResponseType` in `LogInEnums.cs` so serialized enum values remain unchanged.
- Emit `ResponseType.DeleteFailed` from `LogInController.DeleteAccountAsync` catch block instead of generic `ResponseType.Error`, distinguishing deletion failures from general login/provider errors.
- Add optional `_confirmStatusLbl` and optional `Func<ResponseType, string> formatResponse` to `LogInView` so host apps can inject localized text without adding a localization dependency to `DMZ.Legacy.LoginScreen`.
- Compute mutually exclusive `isSelect`, `isConfirm`, and `isGuestCard` flags in `LogInView.SetStatus`, preventing `Signed`-state errors from leaking onto inactive cards.
- Call `ClearStatus()` in `EnableConfirmContent`, `_sureBtn`, and `_guestBtn` click handlers so previous errors clear before retries or navigation.
