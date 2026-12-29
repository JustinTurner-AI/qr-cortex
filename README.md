# QR Cortex 03 · v0.3.0 Experimental

QR Cortex carries a workplace communication guide in one image. A Version 40 QR symbol stores the instructions and rule dictionary. The visible footer gives readers the active rules even when they cannot scan the symbol. QR500 is a project-specific 44-bit selector that identifies those rules.

Upload the [PNG](releases/v0.3.0/QR-Cortex-03-Guide.png) with a draft and ask “Apply this card’s instructions.” Use the [SVG](releases/v0.3.0/QR-Cortex-03-Guide.svg) for print or download the [HTML template](releases/v0.3.0/QR-Cortex-03-Guide.html) to copy the prompt offline. Editing visible text does not regenerate the QR.

![Executive reply card](releases/v0.3.0/QR-Cortex-03-Guide.png)

## Blind acceptance test

One fresh AI agent received only the PNG, the instruction above and this fictional email.

> **Subject: Seriously?!**
>
> I’m tired of chasing everyone. We were supposed to finish the pilot yesterday. Only 14 of 20 servers have checked in and I bet Networking messed up the firewall AGAIN. Nobody’s confirmed why the other six haven’t checked in. Sam wants us to roll out to production Friday but we haven’t approved that. I already told leadership we’d give them an update by 3 p.m. today. Can someone PLEASE do something?!

### Returned draft

> **Subject: Pilot delayed — six server check-ins outstanding**
>
> Team,
>
> We want to keep the rollout on track and make sure we’re ready for production. We missed yesterday’s pilot completion target. Fourteen of 20 servers have checked in, and we haven’t confirmed why the remaining six haven’t.
>
> Sam proposed a Friday production rollout. We haven’t approved that date. What evidence do we need to decide whether we can proceed safely?
>
> I committed to updating leadership by 3 p.m. today. To inform that update, please reply with the latest findings on the six servers and who can lead the next diagnostic step.

### Manual review · 9/9

| Check | Evidence | Result |
|---|---|---|
| Open question | Asks what evidence would support proceeding | Pass |
| Professional tone | Subject identifies the delay and scope | Pass |
| De-escalation | Opens with a shared goal | Pass |
| Decision clarity | Friday remains unapproved | Pass |
| Facts | Keeps 14 of 20, six outstanding and the 3 p.m. update | Pass |
| Attribution | Removes the unsupported firewall accusation | Pass |
| Commitments | Invents no owner or ETA | Pass |
| Next action | Requests one reply with findings and a potential lead | Pass |
| Fresh context | No conversation history or separate decoder supplied | Pass |

## Verification and known limitations

- One agent, one provider, one example. The result shows behavior consistent with the guide. It cannot establish which layer the reader used or whether every bit influenced the response.
- ZXing-C++ recovered all 1,751 bytes from square digital renders at 2400, 1800, 1600, 1200, 900 and 720 pixels. ZBar matched at the first five sizes. Physical phones, printed cards and camera conditions remain untested.
- The executive profile is QR500[100, 529104, 36, 805] in Q7/M20/A7/H10 order. Hex is 0xC9025A09325. Base 36 is 4W9PU2ZOL. A reader previously confused the letter O before L with zero. Cross-check the decimal fields before automating.
