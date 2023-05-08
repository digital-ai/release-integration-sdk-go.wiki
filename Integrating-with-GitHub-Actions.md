# Using SDK with GitHub actions in plugin repositories
Follow these instructions to setup the SDK package with GitHub Actions. 

## Setup personal access token
Setup a GitHub personal access token with repo access.

![personal-access-token](https://user-images.githubusercontent.com/58340093/206669451-d1f4aac0-124a-41da-9f8c-f4b4d83a3c52.png)

## Setup repository secret
Setup GitHub access token repository secret

![repo-secret](https://user-images.githubusercontent.com/58340093/207021224-9628a505-be6c-492f-8186-7fb583269379.png)

## Configure .gitconfig when pulling from GitHub
Set the git config to use the token when pulling from GitHub and set the GOPRIVATE environment variable to tell Go that this Go module is private.
```
jobs:
  build:
    name: Build Plugins
    runs-on: ubuntu-latest
    env:
      GOPRIVATE: github.com/digital-ai/release-integration-sdk-go
      GH_ACCESS_TOKEN: ${{ secrets.GH_ACCESS_TOKEN }}
      GH_USER_NAME: ${{ github.actor }}
    permissions:
      packages: write
      contents: write

    steps:
      - uses: actions/checkout@v3
      - run: git config --global url.https://$GH_USER_NAME:$GH_ACCESS_TOKEN@github.com/.insteadOf https://github.com/
```

## Examples
For workflow examples see [release-k8s-integration](https://github.com/digital-ai/release-k8s-integration/blob/master/.github/workflows/build.yml) and [release-argocd-integration](https://github.com/digital-ai/release-argocd-integration/blob/master/.github/workflows/build.yml) project workflows.