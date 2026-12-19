<!-- Agent file. Human version: human/go.md. When you edit this file, update that one too. -->
<stack name="go" applies="projects with go.mod">
- HTTP: use the standard library net/http, with Go 1.22+ ServeMux patterns ("GET /items/{id}", r.PathValue). Don't add chi, gin, echo or similar unless the project already uses one.
- Migrations: use pressly/goose. Don't use golang-migrate unless the project already does.
- Errors: wrap them with fmt.Errorf("context: %w", err). Never drop an error, and don't use `_ =` on one unless the reason can't be avoided. Use errors.Is/As instead of comparing strings.
- Context: pass ctx as the first parameter through I/O paths. Don't store it in structs.
- Concurrency: every goroutine needs an exit path (ctx or done). Run the tests with -race whenever the change touches concurrency.
- Don't use interface{} or any to dodge typing. Define small interfaces where they are consumed.
- Checks to run, if the project has them: gofmt -l . (should print nothing), go vet ./..., golangci-lint run, go test ./... (add -race where it applies), go build ./...
- Tests: table-driven, using the standard testing package, plus httptest for handlers. Test behavior, not internals.
</stack>
