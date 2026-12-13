# ElevenLabs Pricing: What Each Plan Costs, How Many Minutes You Actually Get, and Which Tier You Need

ElevenLabs lists six tiers: Free at $0, Starter at $6/month, Creator at $22, Pro at $99, Scale at $299, and Business at $990. Annual billing knocks two months off, so the effective monthly rates run $5, $18.33, $82.50, $249.17, and $825. Enterprise is quoted per contract.

Most individual creators land on Starter or Creator. The jump to Pro only makes sense past roughly 550 minutes of finished audio a month, and that number comes from the credit math below rather than from the plan names.

Two things trip people up more than the sticker prices. First, credits are charged every time you generate, not every time you download, so a script you re-record three times costs three times as much as its character count suggests. Second, the cheaper annual rate and the $1 first-month promotion are mutually exclusive, and the promotion disappears on December 15.

> **Quick verdict:** Starter ($6/month, 30,000 credits) is the cheapest plan with a commercial license and Instant Voice Cloning. Creator ($22/month, 121,000 credits) is the first tier with Professional Voice Cloning and the one most weekly publishers need. Pro ($99/month, 600,000 credits) adds 44.1kHz PCM output through the API and 192kbps audio, which matters if you run a production pipeline, not if you just want better-sounding narration.

👉 [Compare all ElevenLabs plans and current prices](https://try.elevenlabs.io/trytts)

## Every ElevenLabs plan side by side

| Plan | Monthly | Annual (per month) | Credits/month | What it adds | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | — | 10,000 | Testing only, no commercial license | [Start on the free plan](https://try.elevenlabs.io/trytts) |
| Starter | $6 | $5 | 30,000 | Commercial license, Instant Voice Cloning, 20 Studio projects, Dubbing Studio | [Get Starter](https://try.elevenlabs.io/trytts) |
| Creator | $22 | $18.33 | 121,000 | Professional Voice Cloning, extra credit top-ups | [Get Creator](https://try.elevenlabs.io/trytts) |
| Pro | $99 | $82.50 | 600,000 | 44.1kHz PCM audio via API, 192kbps quality | [Get Pro](https://try.elevenlabs.io/trytts) |
| Scale | $299 | $249.17 | 1,800,000 | 3 workspace seats, team collaboration, 3 Professional Voice Clones | [Get Scale](https://try.elevenlabs.io/trytts) |
| Business | $990 | $825 | 6,000,000 | 10 seats, 10 Professional Voice Clones, low-latency TTS from about 5¢/minute | [Get Business](https://try.elevenlabs.io/trytts) |
| Enterprise | Custom | Custom | Custom | DPA/SLA terms, HIPAA BAA, custom SSO, elevated concurrency, managed dubbing | [Ask about Enterprise](https://try.elevenlabs.io/trytts) |

All prices are in USD and exclude taxes, which are added at checkout. Seats work the same way across the self-serve tiers: Free through Pro include one full seat plus 20 basic seats, Scale includes three full seats, and Business includes ten.

Scale and Business also bundle Professional Voice Clones into the plan, three and ten respectively. On Creator and Pro you get Professional Voice Cloning as a feature but pay for additional clones separately if you need more than the included allowance.

Enterprise is the only tier where the pricing page declines to give a number. What it lists instead is the paperwork larger buyers ask for: custom data processing agreements with SLA assurances, HIPAA business associate agreements, SSO, higher concurrency ceilings, and fully managed dubbing through Productions.

## What a credit actually buys

On the website, text to speech costs 1 credit per character on every model. There is no discount for picking a faster model in the app. A single generation can run up to 10,000 characters on Eleven v4 and 5,000 characters on the other models, so a long chapter has to be split.

Through the API the pricing changes. Eleven v4, v3, and Multilingual v2 still cost 1 credit per character, but Turbo, Flash, and v3 Conversational cost 0.5 credits per character. The same allowance produces twice as many characters if you route through a low-latency model.

Credits are one shared pool across every product, which is where budgeting gets harder than the plan table suggests:

| Product | Credit cost |
| --- | --- |
| Text to speech (web app) | 1 per character, all models |
| Text to speech (API, Turbo/Flash/v3 Conversational) | 0.5 per character |
| Speech to text | 330 per minute |
| Eleven Music | About 900 per minute |
| Sound effects | 200 per generation, or 40 per second with manual duration |
| Voice Changer / Voice Isolator | 1,000 per minute |
| Dubbing | 2,000–13,500 per minute depending on product |
| Image & Video | Varies by model, resolution, and length; shown before you generate |

Dubbing deserves its own note because the range is so wide. Automatic dubbing inside the app costs 2,000 credits per minute with a watermark or 3,000 without. Dubbing inside ElevenCreative runs 5,000 or 10,000. Dubbing v2 costs 13,500 per minute. It is billed per source minute for each target language, so dubbing a 10-minute video into four languages is four separate charges.

ElevenLabs' own tables treat roughly 1,000 credits as one minute of speech. That is an estimate: actual speech rates vary with the voice and with how many pauses the script contains. Treat the "minutes" column on any comparison table, including this one, as a planning figure rather than a guarantee.

👉 [See the current credit allowances on each plan](https://try.elevenlabs.io/trytts)

## What a finished minute of voiceover really costs

A generated minute is not the same as a usable minute. On monthly billing, dividing price by credits gives you the cost per 1,000 characters:

| Plan | Cost per 1,000 characters | Cost per hour of audio (approx.) |
| --- | --- | --- |
| Starter | $0.20 | $12.00 |
| Creator | $0.18 | $10.91 |
| Pro | $0.165 | $9.90 |
| Scale | $0.166 | $9.97 |
| Business | $0.165 | $9.90 |

Those figures assume 60,000 characters per hour. They are calculations from list prices, not published rates.

The gap between Starter and Business is three and a half cents per 1,000 characters. Moving up a tier does not meaningfully lower your per-character cost. You move up for the voice cloning tier, the seats, or the volume allowance.

Now add retakes. ElevenLabs gives you two free regenerations within two hours, but only if the text, voice, and model all stay identical. Change one word, fix how a name is pronounced, add a pause for breath, and the next take bills in full. The free-regeneration concession also does not apply to API calls or Enterprise workspaces.

Assume three takes per finished minute, which is conservative for anything with a client's name in it:

- Starter: about $0.60 per finished minute
- Creator: about $0.54 per finished minute

A one-minute Short costs roughly 54–60 cents in credits. An eight-minute YouTube video costs $4.32–$4.80. That eight-minute video at three takes consumes about 24,000 credits, which is most of Starter's entire monthly allowance for a single video.

The API is a different price structure entirely. Text to speech runs $0.08 per 1,000 characters on Eleven v4, v3, and Multilingual v2, and $0.04 on v4 Turbo, v3 Conversational, Flash, and Turbo. That works out to about $4.80 per hour of audio on the quality models and $2.40 per hour on the fast ones. The API page states the dollar rates are identical on every plan, so a subscription is effectively prepaid usage plus the studio, voice library, and licensing.

Other API rates, for completeness: speech to text at $0.20 per hour on Scribe v3 or v2 and $0.22 per hour on the live and realtime variants; music at $0.15 per minute; sound effects and voice changer/isolator at $0.12 per minute; Dubbing v1 at $0.33 per minute and Dubbing v2 at $2.20 per minute.

## The rules that decide whether your credits survive the month

These are documented in the pricing FAQ and help pages, and they change the arithmetic more than the plan prices do.

**Unused credits roll over, but not indefinitely.** On paid plans, leftover credits carry for up to two months, capped at twice your monthly quota, with a total balance ceiling of three times the quota. A Creator subscriber can therefore hold up to 363,000 credits. Rollover ends the moment you downgrade or cancel, and the Free plan never rolls over.

**Downgrading forfeits the balance.** Move up a tier and the billing cycle restarts immediately, with unused credits folded into the new allowance. Move down or cancel and the current plan runs to the end of the cycle, then the workspace drops to Free and any remaining paid credits are gone. Cancel with a large rolled-over balance and you are throwing away paid generation.

**Top-ups expire separately.** Pay-as-you-go credit purchases are billed apart from the subscription and expire 12 months after purchase. They do not extend your monthly quota.

**Every generation is charged, downloads are free.** Regenerating the same line because you changed your mind about the pacing costs full price. Downloading the file you already generated costs nothing.

**Free cannot be used commercially.** The commercial license starts at Starter. If the audio ends up in a monetized video, a client deliverable, or a podcast with ads, $6/month is the floor.

**Image & Video is included from Starter but restricted on Free.** Free accounts get images only, up to three per day. API access to image and video generation requires Pro or above.

**Payment methods are narrower than you might expect.** Credit card, Apple Pay, and Google Pay work. UPI is available in India with charges in INR; everyone else pays USD. Prepaid cards are not accepted directly.

## First month for $1 versus annual billing

The current promotion gives you the first month of Starter for $1 and the first month of Creator for $11, then reverts to $6 and $22. It ends December 15, applies to monthly billing only, and can be used once per account. Pro, Scale, and Business have no first-month offer.

So which is cheaper in year one? Run the arithmetic for Starter:

- Monthly with the promotion: $1 for month one, then 11 months at $6 = **$67**
- Annual billing: **$60**

Annual still wins by $7, and it wins without the promotion in play at all. For Creator the same comparison gives $11 + (11 × $22) = $253 on monthly with the promotion, against $220 annual. The promotion is a way to test a plan cheaply, not a way to beat the annual rate.

The tradeoff is commitment. Annual billing locks you in for twelve months, and the rollover and downgrade rules above still apply. If you are unsure whether you need Professional Voice Cloning, take the $1 or $11 first month, decide within those four weeks, then switch to annual if you stay.

One caveat on timing: a Black Friday discount on annual plans ran through December 1 and has ended. If you are reading this after mid-December, check the pricing page for whatever promotion is live rather than assuming the $1 offer still applies.

👉 [Check which first-month offer is live right now](https://try.elevenlabs.io/trytts)

## Which plan fits your actual output

These estimates assume 1,000 characters per minute and three takes per script. They are planning figures, not guarantees.

**One Short per week.** A one-minute script is about 1,000 characters, times three takes, times 4.33 weeks, which lands near 13,000 credits. Starter's 30,000 covers it with room to spare. Free's 10,000 does not, and Free has no commercial license anyway.

**One Short per day.** Thirty videos at 3,000 credits each is 90,000 credits. That is past Starter, so Creator at $22.

**One eight-minute YouTube video per week.** 8,000 characters times three takes times 4.33 weeks is roughly 104,000 credits. Creator covers it with about 17,000 left over for testing voices and fixing pronunciation.

**Any video in your own cloned voice.** Creator at minimum, regardless of volume, because Professional Voice Cloning starts there. Starter includes only Instant Voice Cloning, which builds a voice from a short sample and sounds noticeably less like you on long scripts.

**A scripted series with a consistent narrator and a client review cycle.** Pro, not for the audio quality but for the 44.1kHz PCM output through the API, which matters if the audio gets mastered or synced to picture downstream.

**A team of three or more editing in one workspace.** Scale, at $299 for three full seats and 1.8 million credits.

**Ten seats and latency-sensitive voice agents.** Business. It also advertises low-latency text to speech at rates as low as 5 cents per minute, which is a different pricing model from the credit-based app tiers.

The Pro threshold deserves a specific number. Creator plus top-up credits reaches $99 at roughly 549 minutes of audio per month, since $22 plus 428 extra minutes at $0.18 each lands at $99. Below about 550 minutes a month, staying on Creator and buying extra credits is cheaper than upgrading. Above it, Pro's included allowance wins.

## When you do not need to pay ElevenLabs at all

If you publish one or two videos a month and just want to hear how a script sounds, the Free tier gives you 10,000 credits and access to most of the product surface. You cannot use the output commercially, and you cannot roll credits over, but for evaluating whether a voice suits your script it costs nothing.

If you only need text-to-speech characters and already have your own editing, mixing, and publishing pipeline, price the API rather than the app plans. At $4.80 per hour for the quality models and $2.40 per hour for the fast ones, the API undercuts every app tier's effective hourly rate, because the app tiers bundle the studio, the voice library, and the licensing into the price.

And if the voiceover is the cheap part of your production, the plan tier is not where your money goes. Scriptwriting, editing, and graphics usually cost more per finished minute than the credits do. Optimizing which ElevenLabs tier you buy before you know your monthly volume is solving the smaller problem.

## Before you check out

Two things are worth confirming on the page itself, because both change faster than any article can track.

First, whether the $1 Starter or $11 Creator first-month offer is still running. It ends December 15 and applies to monthly billing only, one use per account. If it has expired, annual billing at $60 for Starter is the better deal anyway.

Second, whether you need Professional Voice Cloning. It is the single feature that forces the jump from $6 to $22, and it is the one thing you cannot add to Starter at any price. If a short sample of your voice is good enough, Starter plus top-up credits will carry a weekly publishing schedule for a year.

If neither of those applies and you just need to know which tier to buy: one video a week is Starter, daily publishing is Creator, teams start at Scale, and Enterprise exists for the contracts rather than the credits.

👉 [Start with Starter, Creator, or compare every tier](https://try.elevenlabs.io/trytts)
