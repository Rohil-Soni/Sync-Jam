# SyncJam — Mentor Guide to Writing Your plan.md

Nov 7, 2026 · @Rohil

## How to use this guide

You write the plan.md; this guide tells you what goes in it, what to research first, and which questions each section must answer. I will not write code — only concepts, questions, numbers and reading.

**Rules of our mentorship**

- **You write, I review.** Fill one section of your plan.md, send it to me, I critique it like a reviewer would.
- **Every claim needs a number or a source.** "Low latency" is not a requirement; "devices within 5 ms of each other" is.
- **Measure before you optimise.** Each milestone ends with an experiment, not just working code.
- **Keep a decision log.** Every time you pick X over Y, write one line on why. This is how real architects work.
- **Prototype on laptops first, phones later.** Laptops let you see packets and logs easily; phones add Bluetooth, battery and OS limits on top.

**Project codename used here: SyncJam** (rename it to whatever you like).

## Reframing the problem

The fix is not "send packets with equal delay" — it is "agree on one clock, then schedule every device to play the same sample at the same clock time." This one idea will reshape your whole architecture.

**What you observed is real.** A T3 reviewer measured [about one second of latency between two devices in Jam, and the non-host device sometimes failing to line up songs](https://www.t3.com/news/new-spotify-feature-is-my-jam-literally). That matches your "member changes song → mismatch" bug.

**Your hypothesis to test (not assume):** "every packet goes through the host." More likely, each phone streams audio from Spotify's own servers, and the host only owns the shared queue — Spotify describes Jam as [everyone adding to a shared queue from their own devices](https://newsroom.spotify.com/?p=25175). If each phone fetches, buffers and decodes on its own, whoever finishes buffering first starts first. That is a "start when ready" design, and it guarantees drift on every song change. Your first research task is to verify this with a packet capture (see Homework).

**Why member-initiated changes are worse (a theory for you to check):** the command takes an extra hop — member → server → host — while the member's own player reacts immediately. Two devices react to the same event at different times, and nothing pulls them back together.

**Split the problem into four sub-problems.** Each one is a chapter of your plan:

1. **Clock sync** — every device knows the same "now" to within about 1 ms.
2. **Media distribution** — every device has the audio before it must play it (buffering).
3. **Output latency compensation** — each device knows how long its own path takes (app → OS mixer → Bluetooth → speaker) and starts early by that much.
4. **Drift correction** — two crystals never tick at exactly the same rate, so devices slowly slide apart and must be nudged back.

**One correction on "distance":** radio waves travel at light speed, so 50 m of Wi-Fi or Bluetooth costs about 0.17 microseconds — irrelevant. The real delays are buffers inside the Bluetooth stack and Wi-Fi jitter. The distance that does matter is sound in air: about 2.9 ms per metre (next section).

## The numbers your design must respect

Design for devices up to 50 m apart, 2–8 phones (stretch: 16), and a sync error under 5 ms between speakers. Copy this table into your plan.md and re-check each row yourself.

| Quantity | Value | What it means for you | Source |
| --- | --- | --- | --- |
| Large banquet hall | \~25 × 31 m, 779 m², 900–1,000 people | Typical "large" hall: farthest devices \~40 m apart | [Canyon Woods hall](https://www.canyon.ph/?p=4222) |
| Very large hotel ballroom | \~2,000–2,600 m² | Worst case: \~50 × 50 m, diagonal \~70 m | [Tokyo hall ranking](https://en.global-produce.jp/whatsnew/blog/banquet-halls-in-the-heart-of-tokyo-event-hall-size-ranking-best-5/) |
| Space per guest | 12–15 sq ft seated | Lets you convert guest count to hall size | [Coohom](https://www.coohom.com/article/how-to-choose-the-right-banquet-hall-size-for-your-event) |
| Bluetooth latency, wired baseline | 7 ms | Your reference point | [RTINGS](https://www.rtings.com/headphones/learn/latency) |
| Bluetooth latency, SBC / aptX | 173 ms / 166 ms (one headset) | Huge, and different per speaker — must be measured | [RTINGS](https://www.rtings.com/headphones/learn/latency) |
| Bluetooth latency, aptX LL | 34 ms | Only if phone and speaker both support it | [RTINGS](https://www.rtings.com/headphones/learn/latency) |
| Bluetooth latency range | 30–300 ms | Design for the whole range | [Outer Audio](https://www.outeraudio.com/bluetooth-speaker-latency-explained/) |
| Classic Bluetooth phone range | \~10 m indoors (approximate) | Each phone must sit near its own speaker | memory — verify |
| Wi-Fi LAN round trip | \~1–5 ms, spikes of tens of ms (approximate) | Clock sync must filter out the spikes | memory — measure it |
| Wi-Fi power-save delay | up to \~100 ms (beacon interval \~102 ms, approximate) | Phones sleeping their radio wreck timing | memory — verify |
| Speed of sound | 343 m/s ≈ 2.9 ms per metre | 40 m of air = \~117 ms. Bigger than all network error! | physics |
| Best open-source sync achieved | typically under 0.2 ms | Proof that sub-ms sync is possible on a LAN | [Snapcast](https://github.com/yuyuyuyuyuyuyuyuyuyuyuyu/snapcast) |
| Spotify Jam participants | up to 32 | Your scale benchmark | [Androidayuda](https://en.androidayuda.com/applications/general/Spotify-Jam%3A-How-Spotify%27s-new-collaborative-feature-works/) |

**The insight hiding in this table:** in a 40 m hall, a guest standing next to speaker A hears speaker B about 117 ms late, even with perfect electronics. So define "in sync" carefully in your plan. Two options:

- **Electrical sync:** the same sample leaves every speaker at the same instant. This is your core goal.
- **Acoustic sync (stretch):** farther speakers are deliberately delayed relative to a main speaker, like concert "delay towers." This is an extra offset on top of electrical sync.

**Perception thresholds to research (approximate, verify them):** two speakers less than \~1 ms apart sound like one source; \~1–30 ms gives a smeared or "phasey" sound; beyond \~30–40 ms you hear a distinct echo. Search "precedence effect" and "Haas effect."

## Concepts you will learn, layer by layer

This project touches every layer of the network stack, which is exactly why it is a great learning project. Learn each concept just before the milestone that needs it, not all up front.

| Layer | Concept | Where it appears in SyncJam | Learn it in milestone |
| --- | --- | --- | --- |
| Physical / link | 2.4 vs 5 GHz Wi-Fi, interference, Bluetooth Classic vs LE | Range, dropouts, Bluetooth and Wi-Fi sharing one radio | M5, M6 |
| Link | Wi-Fi power-save mode, Wi-Fi Direct / Wi-Fi Aware | Hidden latency; working without a router | M5 |
| Network | IP addressing, subnets, unicast vs broadcast vs multicast | One host sending to many phones | M1, M3 |
| Network | Service discovery (mDNS / DNS-SD, "Bonjour") | Phones finding each other with no typing | M1 |
| Transport | UDP vs TCP, head-of-line blocking, packet loss | Control messages vs audio stream | M1, M3 |
| Transport | Round-trip time, jitter, timestamps | Measuring the network itself | M1 |
| Distributed systems | Clock sync (Cristian's algorithm, NTP, PTP) | Shared "now" across devices | M1 |
| Distributed systems | Leader / coordinator, consensus-lite, idempotent commands | Who decides when the next song starts | M7 |
| Distributed systems | Lamport clocks, event ordering | Two people pressing "next" at once | M7 |
| Application | Protocol design, message versioning, state machines | Your own SyncJam protocol | M1 onward |
| Audio | Sample rate, frames, PCM, codecs (Opus), jitter buffer | Getting audio to every device | M2, M3 |
| Audio | Output latency, presentation timestamps | Knowing when a sample is actually heard | M2, M6 |
| Audio | Clock drift, resampling, sample insert/drop | Staying in sync for a 3-hour party | M4 |
| Signal processing | Cross-correlation, chirp signals | Measuring speaker delay with the mic | M6 |
| Mobile OS | Foreground services, wake locks, thermal APIs, battery | "Must not heat the phone" | M8 |

Keep a **glossary section** in your plan.md. Every time you meet a new term, add one line in your own words. If you can't explain it in one line, you haven't learned it yet.

## What to read, and how to research

Research in this order for every question: **official spec → a working open-source implementation → your own measurement.** Blogs are for orientation only; never put a blog number in your plan without checking it.

**Your research log format** (one entry per question, in plan.md):

- *Question:* e.g. "How does Snapcast correct drift?"
- *Sources read:* links
- *Answer in my words:* 3 lines max
- *Impact on my design:* what changes in the plan

### Foundations (read first)

| What | Why | Read |
| --- | --- | --- |
| *Computer Networking: A Top-Down Approach* (Kurose & Ross) | Ch. 1–3: layers, delay types, UDP vs TCP. Ch. 9: multimedia networking and jitter buffers | Book; free lectures by the authors exist online |
| *Designing Data-Intensive Applications* (Kleppmann), Ch. 8 | Why clocks lie, and how distributed systems cope | Book |
| Lamport, "Time, Clocks, and the Ordering of Events" (1978) | The classic paper on ordering events without a shared clock | Short paper, search the title |

### Specs (primary sources)

| Spec | Read for |
| --- | --- |
| [RFC 5905 — NTPv4](https://www.rfc-editor.org/rfc/rfc5905) | Offset and delay formula, filtering bad samples |
| [RFC 3550 — RTP](https://www.rfc-editor.org/rfc/rfc3550) | Media timestamps, sequence numbers, the jitter estimate (section 6.4.1) |
| [RFC 6716 — Opus](https://www.rfc-editor.org/rfc/rfc6716) | The codec you will likely stream with |
| [RFC 6762 — mDNS](https://www.rfc-editor.org/rfc/rfc6762) and [RFC 6763 — DNS-SD](https://www.rfc-editor.org/rfc/rfc6763) | Zero-config discovery |
| IEEE 1588 (PTP) overview | Sub-microsecond sync; how AirPlay 2 times speakers. Read an overview, not the paid standard |
| [Auracast technical overview (Bluetooth SIG)](https://bluetooth.com/wp-content/uploads/2024/05/2403_Auracast_Overview.pdf) | Bluetooth's own answer to one-to-many synced audio |

### Open-source systems to study (read their docs and architecture, not just code)

| Project | What to learn |
| --- | --- |
| [Snapcast](https://github.com/badaix/snapcast) | The closest thing to your project. Read its binary protocol doc and how it corrects drift |
| [nqptp](https://github.com/mikebrady/nqptp) + shairport-sync | How AirPlay 2 receivers use PTP timing |
| [Oboe](https://github.com/google/oboe) | Google's low-latency audio library for Android; its docs explain latency well |

### Platform docs (when you reach phones)

- [Android audio latency (AOSP)](https://source.android.com/docs/core/audio/latency) — where latency comes from inside Android.
- [AAudio guide](https://developer.android.com/ndk/guides/audio/aaudio/aaudio) and the `AudioTrack.getTimestamp` docs — how to learn when a frame was actually presented.
- [Network Service Discovery](https://developer.android.com/develop/connectivity/wifi/use-nsd) — Android's mDNS.
- [Capturing audio in Android Q](https://android-developers.googleblog.com/2019/07/capturing-audio-in-android-q.html?linkId=69868955) — critical for your "sit on top of any app" goal (see Risks).
- iOS: AVAudioSession `outputLatency`, and Apple's rules on background audio (research only if you target iOS).

### Tools you will use for measuring

- **Wireshark** (laptop) and **PCAPdroid** (Android) — see every packet.
- **iperf3** — measure throughput, jitter and loss on your Wi-Fi.
- **Audacity** — record two speakers with one mic and measure the gap between their waveforms, in milliseconds.
- A spreadsheet — every experiment's results go in a table.

## The big architecture decisions

Eight decisions shape everything; write each one in your plan as a short decision record (context, options, choice, why). My hints are a starting point — you may disagree if your research says otherwise.

| # | Decision | Options | My hint | Decide by |
| --- | --- | --- | --- | --- |
| D1 | Where does the audio come from? | (a) Your own player with local files; (b) capture other apps' audio; (c) control-only: each phone plays from its own music app, you only align timing; (d) official SDKs of music apps | Start with (a). (b) is your dream goal but has hard limits (see Risks). (c) cannot give millisecond precision | Before M2 |
| D2 | Network topology | Star (one coordinator), mesh (everyone talks to everyone), Bluetooth broadcast (Auracast) | Star. Anyone may *request* a song change, but only the coordinator *schedules* it. This directly fixes your "member changes song" bug | M1 |
| D3 | Transport | TCP for control + UDP for audio; all UDP with your own reliability; Wi-Fi multicast vs unicast to each phone | TCP control + UDP unicast audio. Research why Wi-Fi multicast is often slow and lossy | M1, M3 |
| D4 | Clock sync method | NTP-style ping exchanges, PTP, using the phones' GPS/network time | NTP-style, keeping only the lowest-RTT samples. Understand why that filter works | M1 |
| D5 | Output latency compensation | Trust the OS-reported latency; mic calibration (play a chirp, record it, measure); manual slider | All three as layers: OS value first, mic calibration to correct it, slider as last resort | M6 |
| D6 | Drift correction | Drop or repeat single samples; smooth resampling; restart playback | Start with drop/repeat (Snapcast's approach); learn why resampling sounds better | M4 |
| D7 | Language and platform | Laptop prototype (Python or Go) then Android (Kotlin + C++ via Oboe); straight to Android; cross-platform frameworks | Laptops first for M1–M4. Your sync logic is the same; debugging is 10× easier | Now |
| D8 | Which network carries it | Venue router, one phone's hotspot, Wi-Fi Direct | Hotspot for MVP (no venue setup). Measure whether the host phone's hotspot adds jitter | M5 |

**The two-plane idea (the most important architecture concept here).** Real systems split traffic into a **control plane** (small, rare, must be reliable: join, play, pause, next, "start sample 0 at time T") and a **data plane** (big, continuous, can tolerate rare loss: the audio itself). Design them as separate channels in your plan.

**The golden rule for song changes:** never say "play now." The coordinator always says "play track X, sample 0, at shared time *now + lead time*" (e.g. 500 ms ahead). Lead time must be bigger than your worst network delay plus your worst buffering time. Choosing that number is one of your experiments.

&#91;embedded content: SyncJam architecture · 1 coordinator, 3 members, 2 planes\]

Redraw this in your own plan.md as section 7 — then add the coordinator's own speaker, which you'll notice is missing here.

## Your plan.md, section by section

Your plan.md should have 19 sections. Below, each one lists the questions it must answer. Write the answers yourself; leave "TBD + what I need to find out" where you don't know yet.

1. **Title and one-line pitch** — Can a stranger understand the project in one sentence?
2. **Problem statement** — What exactly goes wrong in Spotify Jam? How do you reproduce it, step by step? How many milliseconds is the mismatch (measure it with Audacity)?
3. **Goals and non-goals** — What will v1 do? What will it deliberately *not* do (e.g. iOS, jams across cities, video lip-sync)? Non-goals protect you from scope creep.
4. **Requirements** — Functional: discover, join, control from any member, change songs in sync, late joiners. Non-functional, each with a number: max sync error, max delay after pressing "next", max devices, max distance, max CPU %, battery drain per hour, max temperature rise.
5. **Glossary** — One line per term, in your words.
6. **Research log** — Entries in the format from the reading section.
7. **System overview** — One diagram: devices, roles, the two planes, the speakers. What role can each device take?
8. **Components** — For each component (discovery, session manager, clock sync, scheduler, audio source, sender, receiver, jitter buffer, playout engine, latency calibrator, telemetry): its single responsibility, inputs, outputs, and which devices run it.
9. **Protocol design** — A table of message types: name, sender → receiver, plane, fields (in words), reliable or not. How do you version the protocol? What happens if each message is lost or arrives twice?
10. **State machines** — Device states (e.g. idle → discovering → joining → syncing clock → buffering → playing → recovering) and the events that move between them. Draw it.
11. **Timing and sync design** — Your clock sync method, your lead time, your drift correction, and a latency budget table (below).
12. **Failure handling** — Coordinator's phone dies; Wi-Fi drops for 2 s; a Bluetooth speaker disconnects; someone joins mid-song; two people press "next" within 100 ms of each other.
13. **Performance and power budget** — What runs continuously, how often, and what it costs. Which parts are allowed to wake the CPU?
14. **Security and privacy** — Who may join? How does a session PIN or QR code work? What stops a stranger in the hall from hijacking the music?
15. **Milestones** — Copy the roadmap below and adapt it.
16. **Test and measurement plan** — For every requirement in section 4, how will you measure it?
17. **Decision log** — D1–D8 and every later decision.
18. **Risks and open questions** — With a mitigation for each.
19. **Learning journal** — After each milestone: what surprised you, what you'd do differently.

**The latency budget table** (put it in section 11; fill "measured" as you go):

| Stage | Expected (ms) | Measured (ms) | Varies per device? |
| --- | --- | --- | --- |
| Coordinator decides and sends schedule | TBD |  |  |
| Wi-Fi delivery of control message | 1–50 |  |  |
| Audio arrives and fills jitter buffer | TBD |  |  |
| App → OS audio mixer | TBD |  |  |
| OS → Bluetooth codec → speaker | 30–300 |  | Yes |
| Speaker → listener's ear (air) | 2.9 per metre |  | Yes |
| **Lead time chosen** | must exceed the worst case of the rows above |  |  |

The headings-only skeleton to paste into your file:

```markdown
# SyncJam — Project Plan
## 1. Pitch
## 2. Problem statement
## 3. Goals and non-goals
## 4. Requirements
## 5. Glossary
## 6. Research log
## 7. System overview
## 8. Components
## 9. Protocol design
## 10. State machines
## 11. Timing and sync design
## 12. Failure handling
## 13. Performance and power budget
## 14. Security and privacy
## 15. Milestones
## 16. Test and measurement plan
## 17. Decision log
## 18. Risks and open questions
## 19. Learning journal
```

## Milestone roadmap

Ten milestones, each ending with a measurable exit test. Don't move on until the test passes — every later milestone stands on the earlier ones.

1. **M0 — Research spike.** Measure Spotify Jam's real mismatch; packet-capture a song change; read Snapcast's docs.
   - *Learn:* delay types, how to measure audio offsets.
   - *Exit test:* plan.md sections 1–6 written, with your measured numbers.
2. **M1 — Two laptops agree on time.** Discovery, a control channel, NTP-style clock sync.
   - *Learn:* UDP/TCP, RTT, offset, filtering, mDNS.
   - *Exit test:* estimated clock offset stays within ±1 ms for 10 minutes. Plot it.
3. **M2 — Scheduled start of a local file.** Both laptops already have the same file; the coordinator says "start at time T." Wired speakers only.
   - *Learn:* audio frames, output latency, presentation timestamps.
   - *Exit test:* gap under 5 ms at start and after every "next," measured in Audacity.
4. **M3 — Stream the audio.** Coordinator encodes and sends; members buffer and play.
   - *Learn:* codecs (Opus), packetisation, jitter buffers, packet loss.
   - *Exit test:* no audible dropouts with 5% artificial packet loss (Linux `tc netem` lets you inject loss and delay).
5. **M4 — Drift correction.** Long-running sync.
   - *Learn:* crystal drift, sample insert/drop, resampling.
   - *Exit test:* gap still under 5 ms after 2 hours.
6. **M5 — Move to Android phones.** Same logic, phone hotspot, foreground service.
   - *Learn:* Android audio stack, Wi-Fi power save, NSD.
   - *Exit test:* M2–M4 tests pass on phones with wired output.
7. **M6 — Bluetooth.** Per-device latency compensation and mic calibration.
   - *Learn:* A2DP, codecs, chirps, cross-correlation.
   - *Exit test:* two different Bluetooth speakers within 10 ms of each other.
8. **M7 — Any member controls; things fail.** Member requests, coordinator failover, late joiners, conflicting commands.
   - *Learn:* leader election, idempotency, event ordering.
   - *Exit test:* a scripted "chaos" session (kill coordinator, drop Wi-Fi, double "next") recovers every time.
9. **M8 — Power and heat.** Profile, then optimise.
   - *Learn:* CPU wake-ups, radio power states, Android thermal status.
   - *Exit test:* battery and temperature within the budget you set in section 4, over a 1-hour session.
10. **M9 — Stretch goals.** Capture other apps' audio (Android), Auracast output, acoustic delay mode, a 40 m hall test.
    - *Exit test:* you decide — write it before you start.

## Measuring: experiments and the power budget

The one experiment you'll repeat most is the **two-speaker gap test**: play a sharp click track on both devices, record both speakers with one mic, and measure the gap between the two clicks in Audacity.

**Do it correctly:** place the mic exactly equidistant from both speakers. If it isn't, subtract 2.9 ms per metre of difference. Repeat 10 times and report the median and the worst case, not one lucky run.

| Experiment | Question it answers | Method | Record |
| --- | --- | --- | --- |
| Two-speaker gap | Are we in sync? | Click track + one mic + Audacity | Median and max gap (ms) |
| Clock offset log | Is clock sync stable? | Log estimated offset and RTT every second | Offset vs time plot |
| Wi-Fi quality | How bad is the network? | iperf3 in UDP mode between two devices | Jitter (ms), loss (%) |
| Bad network | Do we survive? | Inject delay and loss with `tc netem` on a Linux laptop | Dropouts per minute |
| Bluetooth latency | How late is each speaker? | Gap test: wired output vs Bluetooth output | Latency per speaker and codec |
| Song-change sync | Does "next" stay in sync? | Gap test on 20 song changes, host vs member pressing | Gap per change |
| Drift | Do we slide apart? | Gap test at 0, 30, 60, 120 minutes | Gap vs time |
| Battery | Phone-friendly? | Android Battery Historian, 1-hour session | % per hour |
| Heat | Phone-friendly? | Thermal status via adb, 1-hour session | Temperature rise |

**Principles for "must not heat the phone"** (turn these into rules in plan.md section 13):

- **Clock sync is cheap.** A few small packets every few seconds. It is not your heat problem.
- **Audio work is the real cost.** Decode each song once, never twice. Avoid re-encoding on members.
- **Let the audio hardware's callback drive timing.** Never spin in a loop checking the clock — busy-waiting is the classic phone heater.
- **Batch the radio.** Send audio in chunks (e.g. 10–20 ms frames grouped together) so the Wi-Fi radio can rest between bursts. Measure the trade-off against latency.
- **Screen off is allowed.** Run as a foreground service, not an activity that keeps the screen awake.
- **Measure before optimising.** Profile first (Android Studio profiler), then fix the top item only.

## Risks and open research questions

The biggest risk is your headline goal: "sit on top of any music app" may be blocked by the operating system or the music apps themselves. That's why v1 plays local files.

| Risk | Why it matters | What we know | Mitigation |
| --- | --- | --- | --- |
| Can't capture other apps' audio | The "works with YT Music / Apple Music" goal | Android 10+ has an AudioPlaybackCapture API; apps can opt out, and [copyrighted music is a stated reason to opt out](https://android-developers.googleblog.com/2019/07/capturing-audio-in-android-q.html?linkId=69868955). The user must also grant record-audio and screen-capture consent | Test each app yourself in M9. Keep local-file mode as the core product |
| iOS is far more closed | Half your users | Not researched yet | Research ReplayKit and background audio rules; mark iOS as a non-goal for v1 |
| Music services' terms of use | Rebroadcasting streams may break them | Not researched yet | Read each service's terms before M9; keep this a personal learning project |
| OS-reported Bluetooth latency is wrong | Speakers drift apart by tens of ms | Latency varies widely by codec and device (see numbers table) | Mic calibration in M6 |
| Wi-Fi power save and hotspot jitter | Random timing spikes | Not measured yet | Filter clock samples; measure in M5 |
| Bluetooth and 2.4 GHz Wi-Fi share one radio | Interference, dropouts | Not measured yet | Prefer 5 GHz Wi-Fi; test both |
| Coordinator's phone dies | Party stops | — | Failover design in M7 |
| Phone heats up | Your hard requirement | — | Power budget, M8 profiling |
| Scope creep | Project never finishes | — | Non-goals list; one milestone at a time |

**Open questions to answer in your research log:**

- [ ] Does a Spotify Jam member's audio come from Spotify's servers or from the host?
- [ ] How does Snapcast estimate clock offset, and how often does it re-sync?
- [ ] Why is Wi-Fi multicast often slow and lossy compared with unicast?
- [ ] Does Android report Bluetooth output latency through `AudioTrack.getTimestamp`, and how accurate is it on your phone?
- [ ] Which music apps on your phone allow audio playback capture?
- [ ] Can a phone send Auracast today, and which of your speakers can receive it?
- [ ] What lead time keeps song changes in sync on your network 99% of the time?

## Your first homework (M0)

This week, write sections 1–6 of plan.md and run two experiments. Then send me what you wrote and I'll review it the way a senior engineer would.

- [ ] **Measure the bug.** Two phones in a Jam, two speakers, one mic in the middle. Record 10 song changes by the host and 10 by a member. Measure each gap in Audacity.
- [ ] **Packet-capture a song change.** Run PCAPdroid on the host and on a member. Which IP addresses does each phone talk to when the song changes? Does the member talk to the host directly? (Hint: look up who owns each IP.)
- [ ] **Read:** Kurose & Ross chapter 1 (the four types of delay) and the Snapcast README.
- [ ] **Write:** plan.md sections 1–6, using your measured numbers in section 2.
- [ ] **Draft:** your first answers to decisions D1–D8, even if you're unsure.
- [ ] **Explain back to me** in 5 lines, in your own words: why "schedule at a shared time" beats "send with equal delay."

## Sources

- [T3 — Spotify Jam hands-on](https://www.t3.com/news/new-spotify-feature-is-my-jam-literally)
- [Spotify Newsroom — Jam announcement](https://newsroom.spotify.com/?p=25175)
- [Androidayuda — Spotify Jam guide](https://en.androidayuda.com/applications/general/Spotify-Jam%3A-How-Spotify%27s-new-collaborative-feature-works/)
- [RTINGS — Bluetooth latency tests](https://www.rtings.com/headphones/learn/latency)
- [Outer Audio — Bluetooth speaker latency](https://www.outeraudio.com/bluetooth-speaker-latency-explained/)
- [Android Developers Blog — Capturing audio in Android Q](https://android-developers.googleblog.com/2019/07/capturing-audio-in-android-q.html?linkId=69868955)
- [Snapcast README](https://github.com/yuyuyuyuyuyuyuyuyuyuyuyu/snapcast)
- [Bluetooth SIG — Auracast overview](https://bluetooth.com/wp-content/uploads/2024/05/2403_Auracast_Overview.pdf)
- [Canyon Woods — banquet hall dimensions](https://www.canyon.ph/?p=4222)
- [Global Produce — Tokyo banquet hall sizes](https://en.global-produce.jp/whatsnew/blog/banquet-halls-in-the-heart-of-tokyo-event-hall-size-ranking-best-5/)
- [Coohom — banquet hall sizing](https://www.coohom.com/article/how-to-choose-the-right-banquet-hall-size-for-your-event)
