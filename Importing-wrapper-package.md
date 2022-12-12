# Importing wrapper package in plugin projects
Follow this steps to be able to download this private go package in your projects.

## Configure .gitconfig
with SSH key as the authentication method:
```properties
[url "ssh://git@github.com/xebialabs/go-remote-runner-wrapper"] insteadOf = https://github.com/xebialabs/go-remote-runner-wrapper
```
with https
```properties
[url "https://${user}:${personal_access_token}@github.com/xebialabs/go-remote-runner-wrapper"] insteadOf = https://github.com/xebialabs/go-remote-runner-wrapper
```

## Set GOPRIVATE env variable
Set the GOPRIVATE environment variable to tell Go that this Go module is private
```
go env -w GOPRIVATE="github.com/xebialabs/go-remote-runner-wrapper"
```

## Add package to go.mod
```
require (
    github.com/xebialabs/go-remote-runner-wrapper v0.x.x
)
```