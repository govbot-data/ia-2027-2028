# Corrections

## 2026-12-30: removed 746 votes that belong to the 2025-2026 session

This session's first scrape (2026-12-30) read Iowa's House and Senate journals from 2026-01-21 to 2026-10-02.
Those are the 91st General Assembly's journals, because the 92nd General Assembly had none posted yet. The scrape
labelled their 746 votes as 2027-2028, and saw each one twice. They were filed under 360 placeholder folders
named after 2025-2026 bill numbers (for example HF 2801 and SF 2096), with no bill data in them.

This commit removes those 360 folders and their entries in the repo's bookkeeping files. No 2027-2028 bill or vote
was removed: the session's 19 bills are unchanged. The 2025-2026 session's votes are in
[govbot-data/ia-2025-2026](https://github.com/govbot-data/ia-2025-2026).

Until the 92nd General Assembly's journals are posted, this session scrapes bills only (chihacknight/govbot#626).
