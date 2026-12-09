# PFC Sim Monitor

A browser-based patient monitor for three prolonged field care (PFC) simulation scenarios: septic shock, severe TBI and appendicitis. Each runs about 40 minutes. The monitor runs on an iPad and is driven from the instructor's phone. Nothing to install.

**Open the monitor:** https://ttalmy.github.io/pfc-sim-monitor/

**Printable instructor guide (Hebrew, A4):** [PDF](https://ttalmy.github.io/pfc-sim-monitor/guide/guide-he.pdf) · [HTML](https://ttalmy.github.io/pfc-sim-monitor/guide/guide-he.html)

## Quick start

**Two devices (recommended)**

1. On the iPad, open the monitor link. Tap **Instructor** (top right), scroll to **Two devices**, choose **iPad: monitor only**.
2. On your phone, open the same link and choose **Phone: controller**.
3. Type the same room code on both (any 3 to 8 digits, for example `4821`) and press **Connect** on each.
4. The status line reads "Showing the controller's patient" on the iPad and "Sending to 1 other device(s)" on the phone. Close the panel on the iPad and set it beside the manikin.

Both devices need internet, but not the same Wi-Fi. The link is direct between the devices (WebRTC via the free PeerJS service); no patient data is involved and nothing is stored on a server.

Bookmark shortcuts that set the role and connect automatically:

- iPad: `https://ttalmy.github.io/pfc-sim-monitor/#display-4821`
- Phone: `https://ttalmy.github.io/pfc-sim-monitor/#controller-4821`

Pick your own code so two groups running at once do not collide.

**One device:** choose **This device: monitor and controls**. **Instructor** opens the panel and **Close** hides it.

## Running a scenario

1. Pick the scenario at the top of the panel and press **Start**.
2. Tap a patient state (S0, S1 and so on) to move the patient there. **Transition** sets how fast the numbers drift.
3. Tap a treatment button when the team gives it. The effect is added with a realistic onset.
4. **Suggestions** offer the next step from the clock and the logged actions. **Go** accepts, **Dismiss** ignores.
5. At the end press **Copy log** and paste it into the debrief notes.

Full timelines, monitor states, action tables, checklists and debrief questions are in the printable guide.

## Tips

- On iPad, use Safari's Share > **Add to Home Screen** for a full-screen monitor, and turn off Auto-Lock.
- Turn **Sound** on once (browsers need one tap before playing audio).
- If the link drops, press **Connect** again on both devices. After changing a device's role, press **Connect** again.
- Only one controller per room code.

## Run it locally (optional)

The monitor is a single `index.html` plus `vendor/peerjs.min.js`. To serve it on your own computer:

```
git clone https://github.com/ttalmy/pfc-sim-monitor.git
cd pfc-sim-monitor
python3 -m http.server 8000
```

Then open http://localhost:8000. Two-device pairing still needs internet for the PeerJS handshake.

## Files

| Path | What |
| --- | --- |
| `index.html` | The monitor and controller (scenario library is inside the file) |
| `vendor/peerjs.min.js` | PeerJS 1.5.5 (MIT) for device pairing |
| `guide/guide-he.pdf` | Printable Hebrew instructor guide |
| `guide/guide-he.html` | Source of the guide |

---

## בעברית בקצרה

**המוניטור:** https://ttalmy.github.io/pfc-sim-monitor/
**המדריך להדפסה:** https://ttalmy.github.io/pfc-sim-monitor/guide/guide-he.pdf

1. באייפד: לפתוח את הקישור, **Instructor**, ואז **iPad: monitor only**.
2. בטלפון: לפתוח את אותו קישור ולבחור **Phone: controller**.
3. להקליד אותו קוד חדר בשני המכשירים (למשל 4821) וללחוץ **Connect** בכל אחד.
4. לבחור תרחיש וללחוץ **Start**. בסוף, **Copy log** לתחקיר.

לשימוש במכשיר אחד: **This device: monitor and controls**.

For training and simulation only. Not a medical device.
