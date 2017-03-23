# Bottles

### Where are the bottles?
The Homebrew bottles for this repo are hosted at https://bintray.com/dartsim/dart.

### How can I build a bottle?
```shell
# e.g., dartsim6
$ brew install --build-bottle dartsim6
$ brew bottle dartsim6
```
See the Homebrew [manual](https://github.com/Homebrew/brew/blob/master/docs/Bottles.md) for the detail.

### How can I upload the bottles?
You first need to signup to [Bintray](https://bintray.com/) and be a member of the [dartsim organization](https://bintray.com/dartsim/dart). Please ask [@jslee02](https://github.com/jslee02) to join in.

Once you become the member, you could upload the bottle as
```shell
curl -T <FILE.EXT> -u<YOUR_BINTRAY_ID>:<API_KEY> https://api.bintray.com/content/dartsim/dart/<YOUR_COOL_PACKAGE_NAME>/<VERSION_NAME>/<FILE_TARGET_PATH>
```

You can find your <API_KEY> at the profile page of Bintray.