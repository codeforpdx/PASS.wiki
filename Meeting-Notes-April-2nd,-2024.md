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
  - resolution: use default <Form /> element instead of <FormSection /> fixes the test, also could add onSubmit prop to <FormSection />, form sections are intended to be wrapped in a <Form />
