# Cal.com on Reddit: Is the Free Plan Really Enough, What Does $37/User Buy, and When Is Self-Hosting a Trap? (Plans Compared)

Reddit threads about Cal.com keep landing on the same three questions: is the free plan genuinely usable, is the per-seat price worth it for a small team, and does self-hosting actually save money. The short answer: Cal.com's free plan covers a single person's booking link, calendar sync, embeds and reminders without charging you, but users report that integrations are where it tightens up, and the settings screens get deep enough that people lose track of what they configured. Team routing, sub-teams, SSO and compliance features sit behind the paid Organizations tier.

Below is what the plans actually cost, where the free tier stops being free in practice, what self-hosting really costs in time, and how it compares to Calendly on the one dimension developers keep bringing up.

> **Quick pick:** one booking link, an embed on your site, Google Calendar sync and reminders → **Free**. Round-robin routing, a custom subdomain, SSO/SCIM and compliance → **Organizations** at **$28/user/month billed yearly**. You need the data on your own server and have someone to maintain it → the self-hosted open-source version, not the commercial cloud plans.
>
> 👉 [See Cal.com's current plans and pricing](https://refer.cal.com/frvps-hb3z)

## Cal.com plans at a glance

Cal.com's pricing page currently lists four tiers. Prices below are the yearly-billed rates shown on the official page; the page displays a "Save 25%" label on the two paid tiers, which implies a higher monthly rate if you pay month to month, but the exact monthly figure isn't stated in the text I could verify. Check the billing toggle at checkout before you commit.

| Plan | What you get | Price | Billing | Best for |
| --- | --- | --- | --- | --- |
| **Free** | 1 user; unlimited event types and calendars; email and SMS notifications; Stripe and PayPal payments; Salesforce and HubSpot sync | **$0** | No card required | Solo founders, freelancers, anyone who needs one booking link |
| **Teams** | Everything in Free, plus 1 team with shared availability, round-robin and collective events, managed event types, routing forms, removal of Cal.com branding, booking analytics | **$12/user/month** | Yearly (Save 25%); 14-day trial | Small teams splitting inbound calls |
| **Organizations** | Everything in Teams, plus unlimited sub-teams, yourcompany.cal.com subdomain, SAML SSO and SCIM, SOC 2 / HIPAA / ISO 27001, role-based permissions | **$28/user/month** | Yearly (Save 25%); 14-day trial | Companies with compliance or IT requirements |
| **Enterprise** | Everything in Organizations, plus dedicated onboarding, SLA and a dedicated database; on-prem available through sales | **Custom** | Annual | Large orgs that need on-prem or contractual guarantees |

Each plan is a separate entry point:

- 👉 [Start on the free plan](https://refer.cal.com/frvps-hb3z)
- 👉 [Compare the Teams plan](https://refer.cal.com/frvps-hb3z)
- 👉 [Check Organizations pricing](https://refer.cal.com/frvps-hb3z)
- 👉 [Request Enterprise pricing](https://refer.cal.com/frvps-hb3z)

One clarification on an older figure you may have seen circulating: a Reddit promo post from December 2025 listed Organizations at $37/user/month and a commercial self-hosted option "from $15/user/month." Those numbers don't match the current pricing page, which shows $28/user/month for Organizations billed yearly and doesn't present a per-seat self-hosted commercial tier in the same way. Treat the current page as the source of truth.

## What Reddit users actually agree on

The positive consensus is specific, and it lines up with how the product works.

**The free plan's booking and calendar limits are genuinely absent.** Users comparing it to Calendly point out that Cal.com's free tier gives unlimited bookings, custom routing logic and multiple calendar connections, where Calendly's basic tier is described as more restrictive. One user summed it up as Cal.com doing "90% of Calendly for free."

**Workflows handle the reminder sequence.** The same user set up 24-hour and 1-hour pre-booking reminders through workflows and ran their business on it, describing the booking flow as smoother than what they'd used before.

**Google Calendar sync works both directions.** A user described authorizing the connection so that Cal.com bookings get written into Google Calendar, while availability shown to bookers is derived from what's already busy in Google Calendar. That's the behavior that prevents double bookings, and it's the first thing to verify for your own setup.

**Embeds are what keep people around.** In a thread asking Cal.com users what would make them switch, the first reply was that the embed already works on their site. Switching costs are real once the embed is live.

**The API is why some developers picked it.** A developer building an AI scheduling agent chose Cal.com over Calendly specifically because Calendly's API is more limited and doesn't allow creating bookings through code. If you're building scheduling into your own product rather than just using a booking link, that difference matters more than any UI comparison.

## Where the free plan stops being free

This is the part the promotional posts leave out, and it's the most useful thing in the Reddit threads.

The complaint from a solo founder in an August 2026 thread was that the free tier gates integrations tightly enough that solo founders end up paying for a base plan just to connect the video provider they already pay for. That's a different limitation than "you run out of bookings." The booking volume is fine; it's the third-party connections that push you toward a paid tier. If you already pay for a specific video conferencing tool and need Cal.com to hand off to it automatically, confirm that connection works on Free before you plan around it.

The second complaint is navigation. The same user said every toggle seems to spawn two more settings pages, and a week later you forget which page holds the setting you configured. Cal.com's own release notes acknowledge this pattern indirectly: a recent update added a search box to the settings home screen specifically so people can find what they need quickly. Useful, and also an admission that the settings surface is large.

Neither complaint is a reason to avoid the product. They're reasons to spend twenty minutes in the settings before you invite anyone to book, and to write down which page holds your buffer and limit rules.

> If your main reason to upgrade is a video integration, test that integration on Free first.
>
> 👉 [Check what the free plan covers before upgrading](https://refer.cal.com/frvps-hb3z)

## The self-hosting math people forget

Cal.com's open-source story is real, but it changed shape. In April 2026 the company announced it was moving its production codebase to closed source, citing AI-driven vulnerability discovery as the reason, and released a separate MIT-licensed version called Cal.diy for the community to self-host. So "Cal.com is open source, self-host it" now means two different things: the commercial cloud product, which is not open source, and Cal.diy, which is.

That distinction matters for anyone pricing out self-hosting to save money. Cal.diy has no team features at all, so round-robin routing, routing forms and scheduled reminders aren't available at any price on the open version. If you need those, self-hosting isn't an option; you're buying Teams or Organizations.

If you only need a personal booking page on your own hardware, the realistic budget isn't zero. A 4 GB server runs roughly $20–24/month, and that's before your own time on updates and backups. Compared with the Free plan at $0, you're paying a monthly premium for data control, not for savings. That's a legitimate reason to self-host. It just isn't a cost-cutting move.

Deployment difficulty is the other half. Cal.com's co-founder said plainly in a 2022 thread that the team was struggling with its Docker image and had no Docker experience in the core team, relying on the community. As recently as December 2025, a user in a Reddit thread was asking for help deploying to DigitalOcean, saying it ran locally but the Docker file and YAML wouldn't behave. Three years apart and the same friction. Neither data point proves today's state of Cal.diy, but neither suggests a one-click install.

> Self-hosting buys data control; it doesn't reliably buy lower cost or less maintenance.
>
> 👉 [Compare hosted plans against maintaining your own instance](https://refer.cal.com/frvps-hb3z)

## Cal.com vs Calendly, on the dimensions that decide it

The comparison that matters isn't feature counts. It's what each one lets you do at the free tier and how far you can take it programmatically.

|  | Cal.com | Calendly |
| --- | --- | --- |
| Open source / self-hostable | Yes, via the separate MIT-licensed Cal.diy build | No |
| Free tier bookings and calendar connections | Unlimited bookings, multiple calendar connections | Described by users as more restricted on basic features |
| Create bookings through an API | Yes; API v2 for building on Cal.com, plus a separate scheduling API from the same team | Users report the API is more limited and can't create bookings in code |
| Free tier integration limits | Reported as tight; connecting an existing paid video provider often pushes users to a paid plan | Not verified here |
| Team routing and workflows | Round-robin, collective events, routing forms, workflows with timed reminders, on paid tiers | Not verified here |

Calendly is the safer choice if you're already standardized on it across a sales org, if nobody on your team wants to think about hosting, or if your scheduling needs are a single link and a calendar connection with no code involved. Its ecosystem and integrations are mature, and switching costs are real.

Cal.com makes more sense when the free tier's booking flexibility covers you, when you want to embed scheduling in a site or product, or when you need to create bookings programmatically. The API gap is the most concrete difference in the material available, and it's the reason one developer building an AI booking agent went with Cal.com.

## Is the free plan actually unlimited?

For bookings, event types and calendar connections, yes. Cal.com's pricing page states you start free "with no usage limits," and the Free tier lists 1 user, unlimited event types and calendars, email and SMS notifications, Stripe and PayPal payments, and Salesforce and HubSpot sync.

For integrations, the picture is narrower. The Reddit complaint above describes a gate that pushes solo founders to a paid tier to connect a video provider they already pay for. Both things can be true: no cap on how many bookings you take, a practical cap on which external tools you can connect.

## Can I connect Google Calendar on the free plan?

Yes. Calendar connections are part of the free tier, and users describe the sync working in both directions: bookings get written to Google Calendar, and availability shown to bookers reflects what's already on your calendar. Cal.com also added retry logic with exponential backoff for Google Calendar syncing after rate-limit failures during heavy use, which matters if your calendar is busy.

## How much does self-hosting cost?

Budget roughly $20–24/month for a 4 GB server, plus your own time on deployment, updates and backups. That figure comes from a third-party write-up of Cal.com's self-hosting options, not an official price. The open version, Cal.diy, has no team features, so this path only makes sense for a single user or a very simple setup.

## How does team billing work?

Teams is $12/user/month and Organizations is $28/user/month, both shown as yearly-billed rates with a 14-day trial on the paid tiers. Multiply by your headcount to get the real number: a 5-person team on Organizations runs $1,680/year at the listed rate. Whether a monthly billing option exists and what it costs isn't stated in the pricing text I could verify, so check the billing toggle before checkout.

## Are there discounts, trials or refunds?

Both paid tiers list a 14-day trial. The pricing page shows a "Save 25%" label on yearly billing, which is where the effective discount sits. I found no verified information on refund terms or additional promo codes; confirm both at checkout. Ignore any specific percentage discount you see quoted in a Reddit post alongside someone's personal referral link, since that's their referral arrangement, not a public offer.

## What to decide before you click anything

Match the tier to your actual constraint:

- **You need one booking link, an embed and calendar sync** → Free. Don't pay for Organizations to get a booking page.
- **You need round-robin routing, a branded subdomain, SSO or a compliance certificate** → Organizations at **$28/user/month** yearly. Teams at $12 covers routing and analytics if you don't need SSO or compliance.
- **You need the data on your own infrastructure and have someone to run it** → the open-source Cal.diy build, with a server budget and maintenance time factored in. If you need team routing, this path is closed to you.
- **You're building scheduling into a product** → Cal.com, on the strength of its API, not Calendly.

Two things to confirm on the checkout page before you enter card details: whether your existing video conferencing tool connects on the tier you're choosing, and whether the price you're seeing is the yearly or monthly rate. The yearly rates are the ones published; the monthly equivalent isn't spelled out in the pricing text.

👉 [Start with Cal.com's free plan and upgrade only if you hit a limit](https://refer.cal.com/frvps-hb3z)
