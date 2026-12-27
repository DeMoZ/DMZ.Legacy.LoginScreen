# Proposal: Delete-account error status label and response formatter

## Why

When account deletion fails in `LogInController.DeleteAccountAsync` (for example while offline), the controller emits `ResponseType.Error`, which `LogInView` writes to `_statusLbl`, `_selectStatusLbl`, and `_guestStatusLbl`. In the `Signed` state while `_confirmContent` is open, all three labels are hidden for named accounts and `_guestContent` is hidden for guests, so players see no error on the confirmation dialog and guests see a stale error leak onto the guest card after tapping Back. Status strings are also hardcoded in English ("Some Error") with no hook for host-app localization.

## What Changes

- Append `ResponseType.DeleteFailed` in `LogInEnums.cs` and emit it from `LogInController.DeleteAccountAsync` on failure.
- Add optional `[SerializeField] private TMP_Text _confirmStatusLbl` and optional `Func<ResponseType, string> formatResponse = null` parameter on `LogInView.Init`.
- Route `Signed`-state errors in `LogInView.SetStatus` exclusively to `_confirmStatusLbl` when `_confirmContent` is active or `_guestStatusLbl` when `_guestContent` is active and `_confirmContent` is closed.
- Clear stale status messages when toggling `_confirmContent`, retrying deletion (`_sureBtn`), or retrying guest sign-in (`_guestBtn`).
- Replace hardcoded `"Some Error"` fallback text with readable defaults and document `_confirmStatusLbl` and `formatResponse` in `README.md`.

## Impact

- Modified files: `LogInEnums.cs`, `LogInController.cs`, `LogInView.cs`, `README.md`.
- Backward-compatible with existing callers (`formatResponse` defaults to `null`, `_confirmStatusLbl` is optional).
- Paired with host-side prefab wiring, localization, and EditMode tests in `DeMoZ/Chang#135`.
