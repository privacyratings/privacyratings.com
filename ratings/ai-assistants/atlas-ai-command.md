---
name: Atlas AI Command
description: Open-source program for running language and image models on a local PC, with a coding workspace. Online AI services and other PCs can be connected as an option. In beta.
website: https://atlasaicommand.com
source: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command
platforms:
  - windows
  - linux
criteria:
  open_source:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/LICENSE
    note: MIT.
  no_trackers:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/website/content/privacy.html
    note: The app sends no usage statistics to its makers. The website sets no cookies and has no analytics, but some pages ask GitHub's API for the newest version.
  no_ads:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/website/content/privacy.html
    note: Free and open source, with no advertising.
  independent_audit:
    answer: no
    note: No independent audit is published.
  no_training:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/website/content/privacy.html
    note: With a local model and tools off, prompts stay on the PC, and the makers receive none. Online AI services, when chosen, follow their own policies.
  runs_locally:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/SECURITY.md
    note: Models run on the user's own PC. The setting for where work may be sent starts at "This PC only".
  chat_retention:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/website/content/guides/privacy-settings.html
    note: Nothing is stored on the makers' servers. Questions are wiped from the local records once answered, except for proofs, reminders and searches the user keeps.
  no_account_needed:
    answer: yes
    evidence: https://github.com/jeremy-nightcurrentlabs/atlas-ai-command/blob/main/website/content/faq.html
    note: No account is needed. Optional outside services need their own accounts.
---
