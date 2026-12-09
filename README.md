# STACKED

Money basics for your first job and first flat, in two minutes a day.

**Live app:** https://hachaton-seven.vercel.app/

**Challenge:** F4 · Money basics nobody taught us (MNG304, Topic 10 Hackathon)

## The problem

Young people start their first job, sign their first rental contract or open an investing app without the basics: how a payslip and taxes work, what inflation and interest do to savings, what credit and "buy now, pay later" really cost. School rarely taught it and courses feel boring, so they learn from mistakes and from TikTok.

**Our user:** a student or recent graduate with a first salary, who has to make real money decisions this month.

**In their words** (interview by our team, translated from Lithuanian and confirmed by the person we interviewed):

> "When I got my first payslip I didn't even look at it, I was just happy to get paid. When I started renting, it never crossed my mind that rent is due on the 5th while my pay comes on the 10th, so I need money ready for rent and bills before my salary arrives. I still don't fully understand how it all works. I want to learn, just not from dry theory."
>
> Barista, aged 18–24

**Evidence:**

- Only 18% of EU citizens have a high level of financial literacy (European Commission, Flash Eurobarometer 525, 2023). [Source](https://finance.ec.europa.eu/news/eurobarometer-survey-reveals-low-levels-financial-literacy-across-eu-2023-07-18_en)
- 48% of US Gen Z investors learn about investing and finances through social media, more than through any other source (FINRA Investor Education Foundation and CFA Institute, "Gen Z and Investing", 2023). [Source](https://www.finrafoundation.org/sites/finrafoundation/files/Gen-Z-and-Investing.pdf)

## How the quote shaped the app

| What she said | What we built |
| --- | --- |
| "I didn't even look at my payslip" | The first topic, "Your first payslip", and a payslip calculator that shows where every euro of gross pay goes |
| "Rent is due on the 5th, my pay comes on the 10th" | The rainy-day fund planner, the first-flat topic, and "My rent is due before my salary arrives" as a pain the user can choose in their profile |
| "Not from dry theory" | Two-minute levels with hearts, XP and badges. Theory is an optional 1-minute guide, and the long explanation sits behind a "Why?" button |

## The solution

One main task done well: a learning path of short levels. Each level is five questions, takes about two minutes, and ends with a one-line rule the user can remember.

- **Learn:** 4 topics, 12 levels, 60 questions (payslip, first flat, credit, saving and first investing). An optional 1-minute guide before each level, and a personal 5-step plan.
- **Wallet:** a simple tracker with a main account, savings and an emergency fund. The user logs income and expenses by category, marks them essential or not, sets a savings goal and is reminded of it before a non-essential spend. There is a "no income" mode for when a job is lost.
- **Play:** a daily one-question challenge, "Smart or trap?" with 14 real-life offers, and a money type quiz.
- **Tools:** payslip calculator (Lithuania, 2026 rules), savings slider, "Can I afford it?" (from the wallet balance and days until payday, a big purchase, a small regular expense, or a small purchase right now), rainy-day fund planner, and a spending check against the 50 / 30 / 20 guide.
- **Me:** money profile, rank, badges, and a money jargon dictionary with Lithuanian terms.

What brings the user back: Billy the mascot and his mood, a daily goal and streak, hearts, XP, ranks and badges.

## Course theory inside the app

| Course model | Where the user sees and uses it |
| --- | --- |
| Value Proposition Canvas (jobs, pains, gains) | The first two screens. The user picks their own job to be done and their pain, and the app shows the gain. The result is the "Your money profile" card in the Me tab, and it reorders the learning path. The user can change it at any time. |
| Customer segments | The money type quiz sorts the user into one of four segments (Saver, Enjoyer, Planner, Avoider). Each segment gets a different goal and a different 5-step plan. |
| Rapid prototyping and testing with real users | After every level the app asks "Did this level help with your real situation?" and stores the answer. We changed the app during the day based on what the team found while testing (see the build log). |
| Rogers: what makes a new habit get adopted | Low complexity (two-minute levels), trialability (no account, works at once), observability (streak, rank, badges), relative advantage over a textbook (answers about the user's own payslip and purchases). |

## How it is built

- One file, `index.html`. No build step, no framework, no database.
- Progress is saved in the browser of the device. No account, no personal data leaves the phone.
- All examples use made-up numbers. No keys or passwords anywhere.
- Hosted on Vercel from this repository.

## Sources for the calculator

Lithuania, 2026: minimum monthly wage €1,153; tax-free amount NPD = 747 − 0.49 × (gross − 1,153); employee social insurance 12.52% and health insurance 6.98%; income tax 20%.

- State Tax Inspectorate (VMI), changes to the income tax law from 1 January 2026: [vmi.lt](https://www.vmi.lt/evmi/documents/20142/391071/Mokesčių+įstatymo+pakeitimai+nuo+2026-01-01.pdf)
- KPMG Lithuania, tax newsletter, January 2026 (NPD formula): [kpmg.com](https://kpmg.com/lt/lt/izvalgos/mokesciu-ir-teises-naujienlaiskiai/2026-sausis.html)
- Sodra, contribution rates: [sodra.lt/imoku-tarifai](https://sodra.lt/imoku-tarifai)
- Deposit insurance of up to €100,000 per depositor per bank, information sheet for depositors: [swedbank.lt](https://www.swedbank.lt/static/pdf/informacija_indelininkui_lt.pdf)

## AI use

- **Tool:** Claude (Anthropic), used in chat.
- **Used for:** writing the code of `index.html`, drafting the questions and explanations, drafting this README.
- **Tool:** ChatGPT (OpenAI), used to generate the image of our mascot, Billy the panther. We chose the character and its style ourselves and picked the final image. The pose and props were inspired by an illustration we found online, which we gave to ChatGPT as a reference. The background was removed so the image fits the app.
- **What we checked:** Gabija Samoškaitė and Goda Morozaitė tested every screen on a phone and checked the facts and tax rates against the sources above.
- **What we changed:** see the build log in our CoFoundry submission.

## Team

- Barbora Viskontė: Builder
- Gabija Samoškaitė: Product lead and Researcher
- Goda Morozaitė: Tester and video lead
