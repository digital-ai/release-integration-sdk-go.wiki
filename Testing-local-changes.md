# Testing local wrapper changes in plugin projects
Follow this instructions to quickly test the local development version of go-remote-runner-wrapper with plugin projects.

## Editing go.mod file
Use the go mod edit command to edit the `github.com/xebialabs/go-remote-runner-wrapper`
  module to redirect Go tools from their module path to the local directory.
```
 go mod edit -replace github.com/xebialabs/go-remote-runner-wrapper=${replace-with-local-path-to-go-remote-runner-wrapper}
```

After you run the command, the go.mod file should include a replace directive.

```
module github.com/xebialabs/xlr-argocd-remote-integration

go 1.18

replace github.com/xebialabs/go-remote-runner-wrapper => /Users/user/dev/go-remote-runner-wrapper
```

Run the `go mod tidy` command to synchronize the `github.com/xebialabs/go-remote-runner-wrapper` module's dependencies.

The go.mod file:
```
…
require (
	…
	github.com/xebialabs/go-remote-runner-wrapper v0.0.0-00010101000000-000000000000
	…
)
```

You can now test plugins with the local version of go-remote-runner-wrapper.