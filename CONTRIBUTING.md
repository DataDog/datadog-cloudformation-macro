# Contributing

We love pull requests. Here's a quick guide.

Fork, then clone:

```bash
git clone git@github.com:your-username/datadog-cloudformation-macro.git
```

Make your change, update tests and ensure the tests pass. 

For the Datadog Serverless Macro:
```bash
cd serverless
yarn install
yarn test
```

[Sign your commits](#sign-your-commits).

Push to your fork and [submit a pull request][pr].

[pr]: https://github.com/your-username/datadog-cloudformation-macro/compare/DataDog:master...master

At this point you're waiting on us. We may suggest some changes or improvements or alternatives.

## Sign your commits

This repository requires a verified signature on every commit in a pull request. Set up signing before you push your first commit:

1. Create a GPG or SSH signing key, and add it to your GitHub account as a signing key. See [Signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits) in the GitHub documentation.
2. Configure Git to sign every commit. For an SSH key:

   ```sh
   git config --global gpg.format ssh
   git config --global user.signingkey ~/.ssh/id_ed25519.pub
   git config --global commit.gpgsign true
   ```

3. Commit with an email address that you verified on your GitHub account. GitHub shows a commit as verified only when the signing key and the committer email belong to the same account.

If you already pushed commits without a signature, sign them again and force-push. Replace `upstream` with the name of your remote for `DataDog/datadog-cloudformation-macro`:

```sh
git rebase --exec 'git commit --amend --no-edit -n -S' $(git merge-base HEAD upstream/main)
git push --force-with-lease
```

When you open the pull request, keep **Allow edits by maintainers** selected. Then a maintainer can push small changes to your branch, for example to sign the commits again.
