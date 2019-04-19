The following items must be done for each release.

1. Make sure all automated tests are passing
1. Go through [[Acceptance Testing]]
1. Bump assembly version in `AssemblyInfo.cs`
1. Update `Changelog.txt`
   - All code changes logged (with GitHub issue number if appropriate)
   - Release date set
1. Update `Credits.txt`
1. Merge to `master` if this is a stable release
1. Start release build in Jenkins
1. Ensure portable version is correct size (sometimes Firefox folder isn't copied)
1. Ensure GitHub release is correct
   - Release name is correct
   - Tag name set
   - Description contains change log entries
   - MSI and ZIP artifacts are uploaded
   - Pre-release flag is set accordingly
1. Publish GitHub release
1. Ensure links are updated on https://mremoteng.org/download
   - If not, run the `GitHub Pages` job on Jenkins
1. Close the release milestone in GitHub if this is a stable release
1. Update the update channel files in `gh-pages` branch
   - `update.txt` and `update-portable.txt` for stable releases
   - `beta-update.txt` and `beta-update-portable.txt` for beta releases
   - `dev-update.txt` and `dev-update-portable.txt` for development releases
1. Update the download shield icons in the `README.md` file
1. Post about update
   - [Twitter](https://twitter.com/mRemoteNG)
   - [Reddit](https://reddit.com/r/mRemoteNG)
   - [/r/mRemoteNG](https://www.reddit.com/r/mRemoteNG/)
   - [Gitter](https://gitter.im/mRemoteNG/PublicChat)