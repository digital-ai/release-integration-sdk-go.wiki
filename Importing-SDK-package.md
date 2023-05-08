# Importing SDK package in plugin projects
Follow this steps to be able to download this private go package in your projects.

## Configure .gitconfig
with SSH key as the authentication method:
```properties
[url "ssh://git@github.com/digital-ai/release-integration-sdk-go"] insteadOf = https://github.com/digital-ai/release-integration-sdk-go
```
with https
```properties
[url "https://${user}:${personal_access_token}@github.com/digital-ai/release-integration-sdk-go"] insteadOf = https://github.com/digital-ai/release-integration-sdk-go
```

## Set GOPRIVATE env variable
Set the GOPRIVATE environment variable to tell Go that this Go module is private
```
go env -w GOPRIVATE="github.com/digital-ai/release-integration-sdk-go"
```

## Add package to go.mod
```
require (
    github.com/digital-ai/release-integration-sdk-go v0.x.x
)
```