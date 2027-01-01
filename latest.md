# Latest Scan

**Scan time**: 2027-01-01 10:03 Beijing time (UTC+8) / 2026-12-31 18:03 PST

**New activity**: New original post

### Most recent original posts

**Time**: 09:10 Beijing (UTC+8) / 17:10 PST (Dec 31)
**Content**: Happy new year to everyone in Europe and Asia. And soon to the rest of the world. Here is to an amazing 2027 ahead of us. Enjoy a full usage reset to start the year in style.
**Engagement**: ❤ 13.1K | 🔁 516 | 💬 1.9K | 📅 246 | 👁 306K
**Link**: https://x.com/thsottiaux/status/2138805081932001443
**Note**: Quotes his earlier post "5pm PST"

**Time**: 06:10 Beijing (UTC+8) / 14:10 PST (Dec 31)
**Content**: 5pm PST
**Engagement**: ❤ 13.9K | 🔁 560 | 💬 2K | 📅 374 | 👁 1.2M
**Link**: https://x.com/thsottiaux/status/2138759663550452084

**Time**: 02:33 Beijing (UTC+8) / 10:33 PST (Dec 31)
**Content**: On https://github.com/openai/codex/issues/71902

First, if you have training turned off in Codex, we don’t use your data to train our models. We enforce this on the server, regardless of what the client sends us. We’ve confirmed that this was respected here as well.

Now, about the Git diffs. I just went through the code with the team. In June, we shipped a bug in the Codex app that caused it to send local code changes after a turn to our servers even when analytics was turned off. The code that handles Git diffs after a turn took a different path from the rest of our analytics and missed the relevant checks. The data reaches the servers, after which it goes unused. Overall, that’s a pretty unfortunate mistake and isn’t what you would expect to happen.

We’ve disabled the feature and deployed a server-side change to discard these events. We’re also refactoring how we handle these settings so individual features can’t accidentally bypass them.

As part of this, we’ll do an audit to see if we’ve missed anything else and will follow-up with publication of the list of analytics that is intended to be collected when the settings is on. Our intent here is that you can disable all data collection outside of what’s strictly necessary for the normal functioning of the agent.
**Engagement**: ❤ 10.2K | 🔁 531 | 💬 1.5K | 📅 2.2K | 👁 1.2M
**Link**: https://x.com/thsottiaux/status/2138705110570336332

### Most recent replies

**Time**: 02:48 Beijing (UTC+8) / 10:48 PST (Dec 31)
**Content**: Great questions. Let me go through them one by one

[Detailed answers: data stored without processing and is being deleted today; became aware a couple of hours ago after 7:30am; will not retain data so cannot provide what was collected.]
**Engagement**: ❤ 1.1K | 🔁 42 | 💬 108 | 📅 84 | 👁 145K
**Link**: https://x.com/thsottiaux/status/2138708920264990785
**Original post**: @stephendayai — Questions about data retention/deletion, when OpenAI became aware, and whether users can determine what was collected (referencing GitHub issue and prior reports).
**Original link**: https://x.com/stephendayai/status/2138706227781632091

**Time**: 02:36 Beijing (UTC+8) / 10:36 PST (Dec 31)
**Content**: This is not the right time for jokes, but it is a good one.
**Engagement**: ❤ 1.9K | 🔁 7 | 💬 48 | 📅 18 | 👁 119K
**Link**: https://x.com/thsottiaux/status/2138705787627417750
**Original post**: @danyafobead — reaches the server, after which it goes unused / my mom's advice works the same way
**Original link**: https://x.com/danyafobead/status/2138705273321578730

Previous items remain available in the logs.

Full record for Jan 1: [logs/2027-01-01.md](logs/2027-01-01.md).
Full record for Dec 31: [logs/2026-12-31.md](logs/2026-12-31.md).
Full record for Dec 30: [logs/2026-12-30.md](logs/2026-12-30.md).
Full record for Dec 29: [logs/2026-12-29.md](logs/2026-12-29.md).
