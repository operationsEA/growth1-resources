# Activity Log sheet: tabs and columns

Match every column by **header name**. New columns are always appended at the right, so older readers keep working. Never rename, reorder or delete a column the team added. Each tab is also known by its tab id (gid); resolve by gid first, name second.

## Setup tabs (people edit these)

**Config** (key | value | notes)
| key | meaning | default |
|---|---|---|
| timezone | all times and dates | America/New_York |
| business_hours | for gaps, SLAs, held-item ages | Mon-Fri 09:00-18:00 |
| gap_threshold_hours | gap inside business hours worth listing | 2 |
| session_idle_split_minutes | split a chat into sessions | 30 |
| client_reply_sla_hours | business hours before an inbound external email is late | 4 |
| outbound_inboxes | every sending inbox, comma-separated | |
| shared_inboxes | inboxes several people and automations use; never proof of a person | |
| internal_domains | comma-separated | |
| owner_email | the only digest recipient | |
| digest_channel | owner email (default) / in-chat / dashboard-only. Never push | owner email |
| dashboard_url | filled on first run | |
| house_standard | the house scheduled-task standard skill, if any | |
| registry_sheet | skills / schedules / connectors index (file id) | |
| corrections_log | file id and tab of the house corrections log | |
| watchdog_channel | channel id for the task-health post | |
| watched_sheets | file ids whose header rows are snapshotted for process changes | |
| coverage_threshold | below this, the digest says Partial | 70 |
| weekly_rollup_day | day the weekly rollup is built | Monday |
| last_run_through | last date covered; set only after all writes succeed | |

**Team** (name | role | tag | email | slack user id | owns | signature cues | approves)
- `owns`: work types and keywords this role carries (for example "data rooms, syndication, admin"). Drives role-inferred attribution.
- `signature cues`: only cues unique to the person. A shared house signature is not a cue.

**Units** (unit | status | aliases and keywords | domains | file and folder ids | project ids | channel ids | code patterns | task name patterns | source sheet | first seen | last seen | notes)
- `status`: active / auto (confirm) / dormant. Rows are never deleted.
- `source sheet`: the unit's client or deal sheet (file id and tab), used for silence-and-drift checks.

**Logs** (log | kind | file id | tab | date column | who column | text column | tags column | unit | notes)
- `kind`: team-updates / corrections / registry / run-log / domain-log / channel.
- For a channel, `file id` holds the channel id.

## Ledger tabs (the skill writes these)

**Events** (existing columns, then appended): event_id | timestamp_et | date | source | actor | actor_confidence | actor_reason | client/deal | action | object | why | automation | via | duration_min | risk | link | run_id | **unit | role | item_id | ts_quality**
- actor_confidence: tagged / confirmed / automation / role-inferred / unknown. (Older rows may say "inferred": read it as role-inferred.)
- automation: scheduled / autonomous-in-chat / human-confirmed / human-direct / direct-unknown.
- item_id: the permanent id of the object (message, file, task, record).
- ts_quality: exact / approx.

**Emails** (existing, then appended): email_id | timestamp_et | inbox | sender_person | actor_confidence | to_domains | cc | category | client/deal | subject | new_or_reply | attachments | via | response_time_bh | status | link | **unit | role**
- Subjects only. Never bodies.

**Daily Summary** (existing, then appended): date | person | first_activity | last_activity | active_hours | sessions | events | emails_sent | client_emails | median_reply_bh | unanswered | top_clients | gap_hours | automated_share | **scope_type**
- One row per day per scope. `person` holds the scope name; `scope_type` is person / role / unit / automation / total.

**Automation Runs**: date | task_id | task_name | unit | expected_fires | actual_fires | status | footprint | sends_external | sends_internal | drafts | holds | oldest_held_bh | autonomy_level | errors | repeat | notes | run_key
- run_key = task_id|date.

**Changes**: change_id | date | time_et | kind | item | item_id | change | before | after | who | who_confidence | unit | risk | source
- kind: task-created / task-edited / task-enabled / task-disabled / task-deleted / skill-added / skill-removed / skill-changed / connector-changed / autonomy-changed / header-changed / rule-or-decision / correction-fixed / correction-proposed.
- change_id = kind|item_id|date (plus a counter when several on one day).

**Snapshot** (machine state, newest per key wins): captured_at | kind | item_id | name | hash | value
- value: short, for example "cron=… enabled=true push=false perm=auto len=4210".

**Watch List** (formerly Gaps & Flags; existing columns, then appended): date | type | person | start_et | end_et | hours | detail | severity | status | **unit | item_key | act_by | source**
- type: task health / held item / reply waiting / silence or drift / slippage / concentration / clock risk / mismatch / automation risk / coverage gap / no recorded activity / resolved.
- item_key: stable key so the item carries forward and updates in place.
- status: open / watching / resolved.

**Connector Usage**: kept for history; no longer written (its numbers live in Automation Runs). Delete candidate.
