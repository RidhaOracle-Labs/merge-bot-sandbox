# GitHub App merge trial

Only the designated workflow on trunk in the publish-test environment should receive a Contents write token. Both workflows use the same action and environment. Only the repository owner's exact /integrate command on a pull request starts the checks. No pull request code runs. Only the pinned sample commit on PR #1 can be merged.
