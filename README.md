# Conversation tests with talker echo and network delay

Subjective ratings and conversational features from two conversation tests in which pairs of participants
held phone-like conversations under talker echo (dataset B) and talker echo combined with network delay (dataset A).

| Dataset | Impairments | Sessions | Participants | Rating rows | Calls |
|---|---|---|---|---|---|
| `A_echo_netdelay` | talker echo + network delay | 12 | 24 | 310 | 154 |
| `B_echo` | talker echo | 14 | 28 | 354 | 177 |

Each session is one pair of participants who held 13 calls, one per test condition; call 1 is always the reference condition.

## Files

| File | Contents |
|---|---|
| `data/conversation_tests_echo_delay.xlsx` | All tables in one workbook |
| `data/ratings.csv` | One row per participant and call: condition, age, gender and all ratings on the 1-5 scale |
| `data/conversations.csv` | One row per call: conversational features computed from the voice activity of both talkers |
| `data/conditions.csv` | Test conditions with number of ratings and mean scores |
| `data/dictionary.csv` | Description of every column |

Participants and sessions are pseudonymised (e.g. `A_P01`, `A_S01`).

## Columns: ratings

| Column | Description |
|---|---|
| `dataset` | A_echo_netdelay = talker echo + network delay study; B_echo = talker echo only study |
| `session` | Pseudonymous session code; one session = one pair of participants, 13 calls |
| `participant` | Pseudonymous participant code (each person took part in one session) |
| `client` | Side of the call (a or b) the participant used |
| `call_no` | Order of the call within the session; call 1 is always the reference condition |
| `echo_delay_ms` | Delay of the talker echo (ms) |
| `TELR_dB` | Talker echo loudness rating (dB); 65 dB = reference without audible echo |
| `network_delay_ms` | One-way network transmission delay (ms); dataset A only, 0 in dataset B |
| `age` | Age of the participant |
| `gender` | Self-reported gender |
| `speaking-MOS/IOS/DOS` | Ratings after the speaking-only (reading) phase |
| `LIS-MOS/NOI/DIS/COL/LOUD` | Ratings after the listening-only phase |
| `<MOS/IOS/DOS/INT/NOI/DIS/COL/LOUD>_ecs` | Ratings after each conversation (SCT): overall quality, impact of one's own voice on speaking, degradation of one's own voice, interactivity, noisiness, discontinuity, coloration, loudness transformed to the 1-5 MOS scale (extended continuous scale mapping) |

## Columns: conversations

| Column | Description |
|---|---|
| `dataset` | A_echo_netdelay = talker echo + network delay study; B_echo = talker echo only study |
| `session` | Pseudonymous session code; one session = one pair of participants, 13 calls |
| `call_no` | Order of the call within the session; call 1 is always the reference condition |
| `echo_delay_ms` | Delay of the talker echo (ms) |
| `TELR_dB` | Talker echo loudness rating (dB); 65 dB = reference without audible echo |
| `network_delay_ms` | One-way network transmission delay (ms); dataset A only, 0 in dataset B |
| `participant_a / participant_b` | Participant codes on side a and side b of the call |
| `len` | Analysed conversation length (s) |
| `ms, sa, sb, dt` | Ration of conversation in state mutual silence, single talk a, single talk b, double talk  (probability) |
| `sar` | Speaker alternation rate (per minute) |
| `ir` | Interruption rate (per minute) |
| `pra, prb` | Pause rate of talker a / b (number of pauses per minute) |
| `dtra, dtrb` | Double-talk rate of talker a / b (double talk/per minute) |
| `gaps` | Mean time of pauses between speaker changes (seconds) |
| `overlaps` | Mean overlaps of utterances during speaker changes (seconds) |
| `pauses` | Mean time of pauses between speaker continuations  (seconds) |
| `st_ms, st_sa, st_sb, st_dt` | Time conversation sojourns in each state (seconds) |
| `tt_a, tt_b` | Mean turn length of talker a / b (s) |
| `tc_a, tc_b` | Number of turns of talker a / b |
| `temp` | Conversational temperature (degrees) |

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved.
