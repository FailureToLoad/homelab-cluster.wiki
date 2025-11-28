## Requirements

- A linux repo that supports `secret-tool`

This is purely because I don't like storing sensitive information in env variables. If this is overkill or you're on an OS that can't support keyring storage, just update the [local](https://github.com/FailureToLoad/homelab-cluster/blob/main/homelabtools/local/keyring.go) package in homelabtools such that the get and set funcs operate against whatever your preferred value reference pattern is.

- At least two rpi5's
- [talosctl](https://docs.siderolabs.com/talos/v1.11/getting-started/talosctl)
- [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- An azure subscription (or a friend with one)
- [azureCLI](https://learn.microsoft.com/en-us/cli/azure/)

The last two requirements are very optional and just depend on how you're going to store secrets. The external secrets operator can be configured for [many different types of secret stores](https://external-secrets.io/latest/provider/aws-secrets-manager/).
