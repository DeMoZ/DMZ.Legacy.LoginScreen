# Tasks

- [x] 1.1 Append `ResponseType.DeleteFailed` in `LogInEnums.cs` and emit it from `LogInController.DeleteAccountAsync` on failure.
- [x] 1.2 Add `_confirmStatusLbl`, optional `formatResponse` delegate in `LogInView.Init`, mutually exclusive `Signed`-state routing in `SetStatus`, `ClearStatus` calls on `EnableConfirmContent` / `_sureBtn` / `_guestBtn`, and readable English fallback messages in `LogInView.cs`.
- [x] 1.3 Document `_confirmStatusLbl` and `formatResponse` in `README.md`.
- [x] 1.4 Verify behavior via host EditMode tests (`LoginViewPrefabTests` 8/8, `LoginViewStatusTests` 7/7) and Play-mode confirmation dialog error rendering in `DeMoZ/Chang#135`.
