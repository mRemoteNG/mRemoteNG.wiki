Code style is enforced via a top level [.editorconfig](https://docs.microsoft.com/en-us/visualstudio/ide/create-portable-custom-editor-options?view=vs-2017).
Changes to this file can be requested via an individual Pull Request with appropriate justifications.

Pull Requests for the main code base that include .editorconfig will not be approved/merged without justifications for the .editorconfig changes.
We may request that the .editorconfig changes be removed before the PR is accepted.

# Guidelines
- Please make use of simple types and var where possible
- Prefer `using` over `.Dispose()`
- Avoid nesting `using`
- Place attributes on a separate line:
  ```csharp
  [Browsable(false)]
  public RootPuttySessionsNodeInfo RootRootPuttySessionsInfo { get; set; }
  ```
