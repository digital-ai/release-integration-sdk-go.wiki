## How to test local wrapper changes in plugin projects

1. Use the go mod edit command to edit the `github.com/xebialabs/go-remote-runner-wrapper`
  module to redirect Go tools from its module path to the local directory
   ```
    go mod edit -replace github.com/xebialabs/go-remote-runner-wrapper=${replace-with-local-path-to-go-remote-runner-wrapper}
   ```
2. After you run the command, the go.mod file should include a replace directive
   ```
    module github.com/xebialabs/xlr-argocd-remote-integration

    go 1.18

    require (
	    …
	    github.com/xebialabs/go-remote-runner-wrapper v0.0.0-00010101000000-000000000000
	    …
    )

    …

    replace github.com/xebialabs/go-remote-runner-wrapper => /Users/user/dev/go-remote-runner-wrapper
   ```