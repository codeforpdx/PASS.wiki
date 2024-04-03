# PASS Developers Meeting

## Meeting Date
* April, 2nd 2024

## Scribe
- Ian O'Gorman

## Attendance
- Tim Standen
- Ian O'Gorman
- Dion Satcher
- Faddah
- Andy Williams
- Jared Krajewski
- Joshua Cornett
- Robert Drummey
- Ka Hung Lee

## Agenda
- Review PRs

## Notes
- #604 remove project tagging github action - 👍 ready to merge
- #533 basic information form - Andy having issues with one test, currently failing `BassicInfo.test.jsx`
   - resolution: need a `<Form />` element since `<FormSection />` has not onSubmit since `<FormSection />` is really just formatting
   - Probably should rename `<FormSection />` to better describe what it does

- talked about a potential conversion to Typescript
   - some interested volunteers
   - need an incremental approach

- Josh had some questions about functional testing for issue #573 - sharing modal update
   - Ka Hung pointed Josh toward local `local_temp_server_files` for checking local ACLs