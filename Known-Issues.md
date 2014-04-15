This sheet shows the known issues with latest **release(v0.2.0)** version, be aware of them will reduce exceptions and improve your user experience. Some of them might be fixed in up-to-date code. See [Change Log](Change-Log) for getting up-to-date information about what issue has been fixed since last release.

Anything that is related to some version(e.g. `v0.3.0`) is not a promise but a early stage plan.

### Compatibility

#### User

Due to security problem that is described in [#42](https://github.com/gogits/gogs/issues/42), `v0.3.0` will not be compatible with `v0.2.0`. However, we may provide feature that allows you send reset password e-mail to all of your users.

#### Issue

We're going to add a new issue-user relation table for recording statistic information of an issue and a user in a repository in `v0.4.0`, so the current statistic system of issue will be replaced, which program still works with data that are created before `v0.4.0` but has wrong statistic information.

### Git

#### `git push` with error `cannot find parent commit of XXX`

As we've testes so far, this error only occurs when your repository was cloned by something like `git clone --depth=XX` which specified the depth of clone.

#### `git push` was succeed but with extra log

Currently, for testing purpose we put those log(`remote: 2014/03/28 06:53:27 [T] action.CommitRepoAction(start): XX`) into response but it doesn't affect anything to cause fail operation, which however tells you that your push operation was succeed.

### UI

#### Repository viewer(URL: `/:username/:reponame`)

- SSH/HTTPS switch and one-click copy button doesn't work under Firefox