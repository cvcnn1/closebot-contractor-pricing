# AI Lead Response for Contractors: CloseBot's Plans, the Real Per-Message Cost, and When a Contractor Should Skip It

CloseBot runs on three plan types. Free costs nothing up to 100 messages a month, Business bundles 500 messages into a monthly subscription, and Agency bills per message with a white-label portal you can re-bill to clients. What you're actually buying is an AI agent builder that connects natively to HighLevel and HubSpot, which means somebody has to sit down and build the agent. If you want Thumbtack and Yelp leads answered by tomorrow morning with no configuration, CloseBot isn't that product, and the comparison table further down covers the ones that are.

Here's the short version for anyone deciding in the next five minutes.

> **Quick pick:** Start on Free. It costs nothing, it caps at 100 messages, and it tells you whether you'll actually finish building an agent before you pay for one. Move to Business when you're past 100 messages a month and want the message cost inside the subscription. Go Agency only if you're selling lead response to other contractors and need the white-label portal and unlimited seats.
>
> 👉 [Compare the Free, Business, and Agency plans](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

| Plan | Who it's for | Message allowance | What it costs | Link |
| --- | --- | --- | --- | --- |
| **Free** | Testing the builder; one-person shops with light volume | 100 messages/month, then $0.08 per message | $0 | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | A single contracting business with steady lead flow | 500 messages/month included; you raise the ceiling by paying more each month; overage billed at 2× from your wallet | Monthly subscription, confirmed at signup | [See Business plan details](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies and resellers building done-for-you offers | Per message, up to 100k AI replies, unlimited team seats, unlimited training uploads, 15+ templates plus 50+ extras | Billed per message, re-billable to clients | [See Agency plan details](https://closebot.com/plans?fpr=li87) |

Two things the table can't show. The Free plan can't use some of the more advanced job flow actions, so a flow you build on Free may not be the flow you'd build on Business. And the monthly subscription figures for Business and Agency aren't in the plan comparison on the plans page; they're confirmed at signup.

## The cost that isn't in the plan comparison

CloseBot bills in three separate layers, and only the first one looks like a normal SaaS subscription.

**Layer one, the plan.** Monthly, no annual contract mentioned on the plans page.

**Layer two, messages.** One message equals one segment, with one exception: if you use the Agent Node and unlock unlimited tools and instruction size, you're billed token costs instead, which can mean more than one segment per message. Free plans get 100 messages included and pay $0.08 for each one after that. Business plans include 500 and charge a 2× overage rate drawn from a prepaid wallet. Agency plans bill per message.

**Layer three, your AI provider.** CloseBot V2 requires your own Anthropic or OpenAI API key. Token costs are not included in anything CloseBot charges you. Knowledge library storage is billed separately by text volume, at roughly 1MB per thousand pages of text.

Run the arithmetic on a real month. A contractor pulling 150 leads and averaging eight messages per lead sends about 1,200 messages. On the Free plan's overage rate, the 1,100 messages past the cap cost $88 in message fees alone. At the Agency per-message rate, the same 1,200 messages come to about $14. Business sits somewhere between, depending on the ceiling you buy.

That gap is worth pausing on, because the two CloseBot pages disagree about the Agency rate. The plans page lists $0.012 per message that agencies re-bill to clients. The documentation lists $0.006 per message. Confirm which one is live before you build a pricing model around it.

👉 [Check the current per-message rates on the plans page](https://closebot.com/plans?fpr=li87)

## Where your leads have to land first

This is the question that decides whether CloseBot works for a contractor at all.

The integrations named on CloseBot's plans page are HubSpot and HighLevel. Nothing on that page mentions Yelp, Thumbtack, Angi, Google LSA, Google Business Profile, Facebook, or a website form connector. That doesn't mean those sources can't reach CloseBot. It means they reach it through your CRM, not through a direct plug.

So the practical version: if your Angi and Google Ads leads already flow into HighLevel, CloseBot can hold a conversation with them there. If they land in Angi's own inbox, your Gmail, or a ServiceTitan lead record, the path runs through whatever that system already forwards to, and that's the thing to verify before you pay.

Three questions to ask before buying, in this order:

1. Which of my paid lead sources actually sync into HighLevel or HubSpot today?
2. When the agent replies, does the conversation write back to the same record my office staff looks at?
3. If a lead comes from a source that doesn't sync, what's the manual step, and who does it at 8pm?

If you're on ServiceTitan, Housecall Pro, Jobber, or FieldEdge, none of those appear as CloseBot integrations. That's a routing problem, not a dealbreaker, but it's the difference between a weekend project and a month-long one.

## Can the agent quote a price or promise a date?

CloseBot doesn't publish an answer to this, and that's the point worth understanding. It's a builder. You write the instructions, you set the tools, and whatever guardrails exist are the ones you typed in.

Other products in this space handle it differently, and the contrast is useful. Northdesk's assistant Dex comes with a published list of what it won't do: no prices, no dates, no promises, no guessing about work already in progress, and texts like "on my way" only go to clients who agreed to receive texts. Anvil Responder publishes a disclosure rule instead: if a customer asks directly whether they're talking to a bot, the assistant says yes and identifies itself as an automated assistant backed by the business.

With CloseBot, both of those behaviors are yours to specify. If you don't write "never quote a price," nothing in the product stops a confident-sounding agent from inventing one. Same for scheduling commitments and same for disclosure. Budget an hour to write the refusal rules before you switch it on, and test the agent by asking it the five questions you least want answered wrong.

## Which plan fits which contractor

**Under 100 messages a month of real lead conversation.** Free plan, and honestly, at that volume you probably don't need AI lead response. A shared inbox and someone who answers the phone does the job. Casey Response AI says as much on its own site, listing very low lead volume as a reason not to buy.

**100 to 500 messages, already running HighLevel.** Business. You get the full job flow actions, the message cost is inside the subscription, and the wallet overage protection keeps a busy month from becoming a surprise invoice.

**Selling lead response to other contractors.** Agency. White-label client portal, unlimited seats, unlimited training uploads, and per-message costs you re-bill at your own markup. CloseBot's plans page claims 1,000+ agencies use it, which tells you where the product's center of gravity sits.

**Already committed to ServiceTitan or Jobber and not moving.** CloseBot is a build project in that world. A responder that connects by webhook, or an integration layer installed on top of the CRM you already run, gets you to a working first response with less configuration.

**Want it live this week with zero setup.** Not CloseBot. Anvil Responder quotes 48 hours from kickoff to live, including onboarding, at a flat $297 a month for unlimited leads and messages. Astreaux quotes setup in under five minutes and a free 14-day trial, with no public price.

## How CloseBot compares to contractor-specific responders

| Product | Published price | Response claim | Where it sits |
| --- | --- | --- | --- |
| **CloseBot** | Free to 100 messages, $0.08/message over; per-message on Agency | None published | Agent builder for HighLevel and HubSpot |
| **Anvil Responder** | $297/month flat, unlimited leads and messages, no setup fee, month-to-month | Under 2 minutes, with a free-month guarantee that excludes carrier or hosting downtime, scheduled maintenance, and delays caused by your own settings such as manual review before sending | Standalone responder with pipeline and calendar; third-party platforms connect by webhook |
| **Astreaux** | No public price; free 14-day trial | Under 3 minutes average | Standalone responder with Calendly and Google Calendar sync, one-click human takeover |
| **Casey Response AI** | No public price | "Instantly" | All-in-one platform covering leads, scheduling, invoicing, and reporting |
| **Northdesk (Dex)** | No public price; texts require the Texts add-on | "Right away" | Email-first assistant with a published list of things it refuses to do |
| **Desertside** | No public price; integration service | Under 5 minutes target | Response layer built around your existing CRM, explicitly not a replacement for ServiceTitan, Housecall Pro, Jobber, or FieldEdge |

Those response numbers aren't the same kind of number. Anvil's is a guarantee with written exclusions, Astreaux's is an average, and Desertside's is a target. Don't read any of them as an industry standard.

## Limits, and who shouldn't buy

**No refunds.** CloseBot's own wording is blunt about it. What you get instead is a free plan that stays free at 100 messages or less, and a 7-day trial on any paid plan before the first charge.

**Your AI bill is separate.** Own API keys, billed by Anthropic or OpenAI, not by CloseBot. Add it to the total before you compare CloseBot against a $297 flat-rate product.

**The billing dashboard takes work.** A G2 reviewer using CloseBot through HighLevel praised the reply quality and the pay-as-you-go pricing, then said the prepaid wallet makes it hard to see what's consuming credits and when the balance is running low. Auto-reload solved it for them.

**There's a learning curve, even for people who know what they want.** Another G2 reviewer put it plainly: they know exactly what they want to build, and still have to figure out how. An early-adopter review mentions thin documentation at the start.

**Reviews are mixed and the sample is small.** Trustpilot entries include one user calling it too complicated with features that keep changing, one praising it for doing what HighLevel's own AI doesn't, and one complaining about support and losing chatbot history for six months. Treat those as individual experiences, not a verdict.

**Skip it if** you want set-and-forget automation, you're not on HighLevel or HubSpot and don't plan to route through them, or you need contractor-specific quoting rules enforced by the product rather than by your own instructions.

## Questions contractors ask before signing up

**How fast does it respond?** Speed isn't the constraint here. The agent replies when a message arrives in the connected system, and CloseBot publishes no response-time guarantee. The delay that costs you jobs happens upstream, in how quickly Angi or a web form pushes the lead into HighLevel.

**Do I have to replace my CRM?** No. It sits alongside HubSpot or HighLevel. Whether it fits a ServiceTitan or Jobber shop is a separate question with a different answer.

**Will the customer know it's a bot?** CloseBot doesn't publish a disclosure policy. You decide what the agent says when asked, and you should decide it before launch rather than after.

**Can I cancel?** Plans bill monthly and there's a 7-day trial before the first charge. Refunds aren't offered.

**Is SMS included?** CloseBot's pages talk about AI replies and message segments, not about SMS delivery. Whether a reply goes out as a text, an email, or a web chat depends on the channel it arrived through in HighLevel or HubSpot, and SMS in HighLevel carries its own carrier fees.

**What counts as one message?** One segment, unless you're using the Agent Node with unlimited tools and instruction size, in which case token costs apply and a single reply can bill as more than one segment.

## The decision

Free plan if you're under 100 messages a month or you're not sure you'll finish the build. Business if you're past that and already living in HighLevel. Agency only if you're reselling. And if you want a responder answering leads this week without configuring anything, buy a product that ships with the connectors and the guardrails already built.

Two things to confirm before you enter a card: the current per-message rate for the tier you're picking, since the plans page and the documentation disagree, and whether every lead source you pay for actually lands in HighLevel or HubSpot today.

👉 [See CloseBot's current plans and start on the free tier](https://app.closebot.com/a?fpr=li87)
