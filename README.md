# Read-only GitHub App federation trial

Only the designated workflow on trunk in the publish-test environment should receive a read-only installation token. Both workflows use the same action and environment. Only the repository owner's exact /integrate command on a pull request starts the checks. No pull request code runs. No merge is performed.
