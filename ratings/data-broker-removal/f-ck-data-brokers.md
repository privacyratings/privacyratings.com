---
name: f*ck data brokers
description: >-
  Free, MIT-licensed Python CLI and MCP server that drafts, sends, tracks and
  follows up on opt-out and deletion requests. It runs locally and keeps the
  user's records on their computer.
website: https://databrokers.dev/
source: https://github.com/gary23w/f-ck_data_brokers
license: MIT
platforms:
  - windows
  - macos
  - linux
criteria:
  open_source:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers/blob/main/LICENSE
    note: The complete CLI and MCP server are published under the MIT License.
  no_trackers:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers#where-your-data-lives
    note: The CLI stores its state locally, uploads nothing and has no telemetry. The static project site loads only same-origin assets.
  no_ads:
    answer: yes
    evidence: https://github.com/gary23w/f-ck_data_brokers#the-platinum-option-let-agent-garrett-do-it
    note: The free tool has no ads or data sales. Its documentation links to the maintainer's separate paid removal service.
  independent_audit:
    answer: no
    note: No independent audit is published.
---

A deletion request necessarily gives a chosen broker enough information to find
the requester. The project [documents that trade-off](https://github.com/gary23w/f-ck_data_brokers#am-i-handing-my-details-to-brokers-who-never-heard-of-me),
avoids street addresses, birthdays, phone numbers and identity documents, and
lets users choose which brokers receive a request. It also distinguishes a
broker's deletion claim from independently verified deletion.
