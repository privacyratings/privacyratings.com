---
name: DailyVox
description: Voice journal for iOS, iPadOS and Android that transcribes spoken entries on the device and stores them locally, with no account or server. Optional sync uses the user's own iCloud. The app code is published, but the Twin engine is a proprietary package.
website: https://getdailyvox.com
source: https://github.com/intrepidkarthi/dailyvox
platforms:
  - ios
  - android
criteria:
  open_source:
    answer: partial
    evidence: https://github.com/intrepidkarthi/dailyvox/blob/main/LICENSE
    note: The app code is MIT-licensed. The Digital Twin engine is a separate proprietary package.
  no_trackers:
    answer: no
    evidence: https://getdailyvox.com/privacy
    note: The privacy policy states the apps include no analytics, crash reporting or advertising SDKs, and the Android app requests no internet permission. The website loads Google Analytics.
  no_ads:
    answer: yes
    evidence: https://getdailyvox.com/privacy
    note: Free, with no ads. The privacy policy states user data is not sold or shared and that no advertising SDKs are included.
  independent_audit:
    answer: no
    note: No independent audit is published.
---
