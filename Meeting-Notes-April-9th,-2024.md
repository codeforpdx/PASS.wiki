# PASS Developers Meeting

## Meeting Date
* April 9th 2024

## Scribe
- Tim

## Attendance
- Tim Standen
- Ka Hung Lee
- Florian Scherrer
- Faddah
- Joshua

## Agenda
- Present new UI/UX designs - Florian
- Why does inrupt podspaces have such weird URLs? - Kahung

## Notes

- Current designs are in top left under mobile / all screens
- Added a "contacts" / add contact view
- All mobile view, no desktop view
- Ka Hung: we should simplify the document share process
- Contact view: how much information should we display on the contact card?
- Faddah: What is the build target? 
  - Tim And Andy: We would prefer to target browsers.
- Florian: Is it worthwhile to build out a custom UI/UX system for CodePDX?
  - UI/UX libraries are large projects, and require a lot of flexibility in design and library support. It's unclear how often a certain CodePDX project would want to use an in-house library over existing open source UI libraries like Chakra or MUI.
- Kahung: Why does inrupt have different URLs for web Ids and Pods?
  - Web IDs and pods are separate resources. They can be stored in different locations on different servers. Inrupt expects agents to declare the location of their pods with the `pim:storage` field on their web ID. Their systems then use the values in that field to redirect you to the pod.
- Reviewed current PRs - 2 should be closed, 1 is in progress, 2 require reviewers