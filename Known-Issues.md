This sheet shows the known issues with latest **release(v0.2.0)** version, be aware of them will reduce exceptions and improve your user experience. Some of them might be fixed in up-to-date code. See [Change Log](Change-Log) for getting up-to-date information about what issue has been fixed since last release.

### Git

#### `git push` with error `cannot find parent commit of XXX`

As we've testes so far, this error only occurs when your repository was cloned by something like `git clone --depth=XX` which specified the depth of clone.

#### `git push` was succeed but with extra log

Currently, for testing purpose we put those log(`remote: 2014/03/28 06:53:27 [T] action.CommitRepoAction(start): XX`) into response but it doesn't affect anything to cause fail operation, which however tells you that your push operation was succeed.