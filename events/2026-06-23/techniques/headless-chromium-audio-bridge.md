# Headless Chromium Audio Bridge

**Difficulty:** Intermediate (system integration, not coding-tool depth)
**Built during BSOTA #5:** No — demoed running in production at The Commons
**Demoed by:** Speaker 3 (Commons ops + software engineer)

---

## What It Is

When a service has aggressively locked down its API to prevent the workflow you need, the workaround is often: **run the service's web app in a headless browser tab and pipe its audio/output out from there.** The browser is honest about being a real user; the API is the thing trying to block you.

Speaker 3's specific case: Spotify killed direct playback through their API as part of Sony's PlayPlay DRM rollout. He needed to run three independent audio streams across three rooms of The Commons. Workaround: three accounts on a Family plan, each logged into its own headless Chromium instance, each tab's audio routed to one of three USB-relay-extended speakers.

This pattern generalizes far beyond Spotify. Any time you face "the API removed the feature I need but the web app still has it," browser automation + audio/output piping is in the workaround toolbox.

## Why It Matters

This is the technique that took Speaker 3's audio system from "impossible" (per the Spotify API docs) to "running in production for weeks." The point isn't headless Chromium specifically — it's the meta-move:

**When the API closes, the web app is still open.** And the web app is just a client over HTTP that you can drive.

The cost is fragility (the web app can change at any time), latency (browser overhead), and resource consumption (each headless tab is heavyweight). But for a specific use case that the official path explicitly forbids, this is often the only path.

## How To Do It (Speaker 3's stack)

### Step 1: Decide the API really is closed

Don't reach for browser automation lightly. Re-verify:
- Is there an enterprise tier that has the missing capability?
- Is there a partnership program?
- Is the limitation actually about you (rate limits) vs about everyone (DRM)?

In Speaker 3's case, the PlayPlay DRM rollout was a hard external constraint — Sony's choice, not Spotify's. No API path existed.

### Step 2: Model the multi-account reality

Spotify enforces one active stream per account. To run three rooms required three accounts, joined as a Family plan. This is on the edge of TOS-acceptable for personal use; check the specifics for your case before scaling.

### Step 3: Stand up one headless browser per stream

- Chromium with `--headless=new` and audio enabled
- Each instance logged into one account (persistent profile directory, not incognito)
- Each tab loaded to the Spotify web player

### Step 4: Pipe the tab audio

On macOS, virtual audio routing is the hard part. Speaker 3 used a Mac Mini in the internet closet, with 100-foot active USB cables to each of three rooms — digital signal rather than analog, so noise doesn't accumulate. Ground-loop isolators were needed to kill residual buzz from the long runs.

For development, BlackHole or Loopback can simulate this on a single machine.

### Step 5: Wrap with the actual product surface

Speaker 3's host portal pre-populates from the Luma calendar. Each event-host gets controls scoped to their room — pause / skip / favorites / Pomodoro / volume (capped per room to avoid blasting neighbors). When the event ends, the room rejoins the whole-space audio automatically.

Of the entire project, the audio engineering — encoding, virtual routing, the workaround itself — was the part Speaker 3 explicitly leaned on Claude Code for. He's a software engineer but not an audio engineer.

## What Worked

> *"Eventually was like, hey, Claude, I have this idea. Do you think this will work? And then it's like, yeah, let's give it a shot and work from there."*

The full project — Raspberry Pi prototype, hardware iteration, the Spotify workaround, the host portal, the outage announcer — took about a month. Speaker 3's estimate without AI assist: closer to half a year, because each individual audio bug would have taken him a week to surface in isolation, and they were stacked.

The biggest moment of breakthrough was emotional. **"I was very upset, I was telling the pain. And it turns out me and my pain, being able to explain it, was actually the thing that it needed."** Two or three days of being stuck on "you literally cannot play music through this API" before he articulated to Claude: *what if we just use headless Chromium*.

## What's Hard

- **Brittle.** Spotify can change their web player DOM at any time and break the whole stack. You're committing to maintenance
- **Heavyweight.** A Raspberry Pi 4 with 2GB RAM almost handled three streams — but stuttered. A Mac Mini handles it fine. Plan for real resources
- **TOS-adjacent.** Don't deploy this commercially without legal review. For a community space, low-volume, internal use: probably fine. At scale: probably not
- **Audio routing on macOS is its own world.** Plan to learn virtual audio devices, system permissions, and the quirks of `chrome --headless` with audio enabled

## Failure Modes Speaker 3 Hit

- Pi 2GB stuttered on three concurrent streams → upgraded to Mac Mini
- Long USB runs introduced ground-loop buzz → added isolators
- First version of the internet-outage announcer got bolted into the "close" automation because Speaker 3 hadn't separated other automation flows from open/close → reorganized the automation tree

## What's Reusable

The pattern beyond Spotify:
- LLM web UIs that don't expose their best features through API
- SaaS tools that restrict programmatic access for non-enterprise tiers
- Internal corporate apps with no API at all
- Old web apps that survived the API deprecation cycle

In all of these, *the web client is still a client.* If you need to automate it, headless browsing remains the lever of last resort.

## Related

- [Conductor model-switching](conductor-model-switching.md) — another "the official path doesn't fit my workflow" workaround
- The story behind this technique is in the [recap](../recap.md#demo-3--cody-the-commons-audio-system-11654139000)
