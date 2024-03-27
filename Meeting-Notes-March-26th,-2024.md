# PASS Developers Meeting

## Meeting Date
* 2024-03-26

## Scribe
- Ka Hung

## Attendance
- Dion Satcher
- Jared Krajewski
- Ian O'Gormon
- Faddah
- Andy W
- Ka Hung

## Agenda

## Notes
- Ka Hung: Asking for clarification on the development pause
  - Ian: Pause isn't really a pause in development per se, but a pause in new functionality
  - Andy: This would allow the application UX/UI to be updated and developed
- Faddah: Community Feedback for PASS
  - If we want to get feedback from the community, it'll be better to get feedback from the current homeless population nearby
  - Homeless community not exactly a monolith
- Ka Hung: Any technical issues on PASS
  - PowerShell issue (devDependency for npm cross-env package as a potential solution in a new issue)
  - Dion: Open issue on constants and environment variables (we don't have secret passcodes/passkeys/etc.), there might be a better way to deploy these as constants or configuration file
  - PR #542 can be closed, its feature had been superseded by the new user process Tim introduced recently into Development
  - Ian: GitHub Actions workflow for project to issue could be dropped
  - Faddah: Open up a new issue for the GitHub Actions workflow
  - Ka Hung: What to do with UI updates before UX/UI team updates us with new designs
  - Andy: Could certainly build out existing features, but would need to consider potentially breaking changes from design