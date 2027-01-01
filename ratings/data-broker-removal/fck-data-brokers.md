---
name: F*ck Data Brokers
description: >-
  Free MIT-licensed Python tool that drafts data broker deletion and opt-out requests, can send and follow up through the user's mailbox, and stores request history locally. It supports manual sending when mailbox access is not configured.
website: https://databrokers.dev/
source: https://github.com/gary23w/f-ck_data_brokers
platforms:
  - windows
  - macos
  - linux
criteria:
  open_source:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers/blob/main/LICENSE
    note: All code needed to run the local tool is public under the OSI-approved MIT License.
  no_trackers:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers/blob/main/policy.md#9-your-data-and-privacy
    note: The local program has no telemetry and sends nothing to the maintainers. Its documented network calls are to public registries, optional update and password checks, the user's mail provider, and broker form pages.
  no_ads:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers#the-platinum-option-let-agent-garrett-do-it
    note: The local tool is free and has no ads or data sales. Its README links to a separate optional paid service.
  independent_audit:
    answer: no
    note: No independent security or privacy audit is published.
---

The tool does not scan people-search sites for a user's information or prove that a broker deleted anything. Its documentation warns that a request can disclose a name and email address to a broker that did not already have them. Forms and CAPTCHAs remain manual.
