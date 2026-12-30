# Exam Hall

A one-file browser game. You are a student in an Indian school exam hall. The invigilator patrols the aisles; while his back is turned you copy answers from your neighbour's sheet. Get caught and the round ends. Your marks are the score.

Nothing to install, nothing to sign in to. Open the page and play.

## Controls

- **Hold COPY** to copy from your neighbour. Each answer is +10 marks, and every second you copy fills your suspicion.
- **Hold WRITE** to look busy. Suspicion drains while you write, but the exam clock runs 1.9x faster.
- **Tap CHECK ANSWER** to read the answer in front of you before you commit to it. Costs 2.2 seconds of exam time.
- Desktop: `Space` or `→` to copy, `W` or `Shift` to write, `C` to check.

## How a round plays

The clock starts at 80 seconds. The invigilator sits at the front, then gets up and patrols, with a visible red sight cone and a "!" a moment before he turns. Copy inside his cone and you get about three quarters of a second to let go. A second invigilator joins later in the round.

Your neighbour is not reliable. Their answers get worse as the exam goes on, and a wrong copy costs you 10 marks and your streak. Partway through each copy the answer becomes legible: a clean line with a green tick, or a scrawled line with a red cross. Pull out before the copy finishes and nothing is banked and nothing is lost. Some answers come up illegible, and only CHECK will read those.

Every three clean copies in a row raise the multiplier, up to x6. Getting caught or copying a wrong answer resets it.

At the end you get marks, a grade from A1 down to E, and your best score, which is kept on the device. The next round is faster.

## Built for

The Astra 6.3 Game Builders Challenge.

## Files

- `index.html` - the whole game. No build step, no CDN, no fonts, images or audio fetched from the network. Sound is generated in code.
