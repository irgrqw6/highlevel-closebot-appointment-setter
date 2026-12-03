# HighLevel AI Appointment Setter: Native vs CloseBot, What Each Costs Per Month, and Five Ways Bookings Break (Plan Table Included)

An AI appointment setter on GoHighLevel comes from one of two purchases. The native route turns on Conversation AI and Voice AI, billed at $50 or $97 per sub-account per month on top of a platform plan that starts at $97. The other route connects CloseBot over OAuth, free up to 100 messages a month and billed per message after that.

One calendar, text and DMs, a single location: the native stack is enough, and it is cheaper to start. Several calendars or locations, qualification that runs longer than three questions, or clients you want to re-bill with your own markup: CloseBot's per-message model tends to land better. What follows is what each one actually does, how the monthly bill stacks up, and the failure points that decide whether either setup books anything at all.

> **Quick pick.** Single calendar and a text-first pipeline: native Conversation AI on the $50 Growth plan. Multiple calendars, longer job flows, or an agency reselling the agent: CloseBot, which you can test free up to 100 messages a month.
> 👉 [See CloseBot's current plans and start free](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, all three of them

CloseBot sells three plan types. The message allowance is the number that decides which one you land on, because everything else in the product is available across the board.

| Plan | Who it fits | Monthly message allowance | What you pay | Get started |
| --- | --- | --- | --- | --- |
| Free | Testing an agent, one-person businesses, very low volume | 100 messages | $0, then $0.08 per message over the cap | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| Business | A business running its own agent on its own calendar | 500 messages, with a higher ceiling available for a higher monthly fee | Monthly fee includes messages up to your ceiling; overage bills at 2x per message from your wallet | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| Agency | Agencies building done-for-you agents and reselling them | Set per client account | $0.012 per message, re-billable at whatever markup you choose; 7-day trial | [See the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Business pricing scales with the ceiling you pick, so the monthly figure moves with your volume rather than sitting at one fixed number. The plans page also lists unlimited team seats, unlimited training uploads, re-billing of all costs, a white-label client portal and template libraries. The 7-day trial exists only on the agency side, which matters if white-labeling and re-billing are the reason you are looking at CloseBot in the first place, since the business plan does not expose those screens.

One billing detail catches people who build elaborate agents. A message normally equals one segment. If you build with the Agent Node and unlock the larger instruction and tool set, you are billed on tokens instead, and a single message can consume several segments. Long prompts and many tools cost more per conversation than the message count suggests.

## What the native HighLevel setter does, and where it stops

The native setup is four pieces wired together. The calendar holds availability, buffers, minimum notice and conflict rules, and it is the single source of truth for the whole system. Conversation AI handles SMS, email, Facebook, Instagram, WhatsApp and the website chat widget, and books through a booking goal. Voice AI books during a phone call through an appointment booking action. A workflow sends the confirmation, the reminders and the no-show follow-up. Point the text agent and the voice agent at different calendars and you will double book.

The bot type you choose decides how much of the calendar system you can reach. Guided Form Setup writes the bot for you and suits a first build. Prompt Based Bot gives you control of the wording, the qualifying questions and the booking rules. Flow Based Builder runs a fixed path of steps with a Book Appointment action. Only the Prompt Based Bot can book across multiple calendars or use a Services calendar, so an agency that starts on the guided form and later adds a second location ends up rebuilding from scratch.

Behind that sit three calendar options. Single Calendar books into one calendar. Multiple Calendars picks from a description and trigger keywords you write for each one, with an optional fallback. Services (v2) books into a services calendar with staff selection, add-ons and variations; private services are not supported and the bot does not collect online payment inside the booking flow. Voice AI is more flexible than the text side here, since it can choose between eligible calendars based on what the caller says.

Cancellation and rescheduling can be switched on, so a contact who texts "can we move it to Friday" gets moved rather than handed to a human. After a booking you can pause the bot and let your team take over, fire a workflow that sends confirmations and reminders, or just send the booking link and let the contact pick. Run it in Suggestive mode first, where the bot drafts and a person sends, for a week or two. Move to Auto-Pilot once the drafts stop embarrassing you.

Two details from HighLevel's help docs are worth knowing before you write a prompt. The bot reads dates and times against the original message timestamp, so a contact who replies hours later still gets the right Thursday. And calendar descriptions exist only to route the conversation to the correct calendar; anything a customer should hear about your business has to live in the prompt or the knowledge base.

The October 2026 release added two things that change how the native setter behaves. Multi-LLM Providers landed in Labs on 27 October, so Conversation AI can run on Claude or Gemini as well as GPT. The same date brought Outbound Conversation AI Agents with Triggers, which lets the agent open the conversation first from a form fill, lead ad, missed call or tag instead of waiting for a reply.

## The monthly bill, stacked

Conversation AI is not part of any base plan. You either pay per token or put the sub-account on an AI Employee plan, and the AI plan is charged per sub-account, or per enabled location, which is the same thing on your invoice.

| Line item | Price | Billed per | Notes |
| --- | --- | --- | --- |
| GoHighLevel platform | from $97/mo | account | The $20 Starter plan excludes Conversation AI and is only sold to agencies on the $497 plan |
| AI Employee Growth | $50/mo | sub-account | 1,000 Conversation AI responses, 100 Voice AI minutes, unlimited Reviews AI and Content AI |
| AI Employee Unlimited | $97/mo | sub-account | Conversation AI and Voice AI unlimited under fair use |
| Pay per use | token rates | reply | GPT-4.1 Mini sits at $0.40 input and $1.60 output per million tokens |
| SMS, email, phone minutes | usage | message or minute | Separate on every option, including the AI plans |
| WhatsApp | $10/mo | sub-account | Add-on |

Run the arithmetic against your own volume. If a booking takes eight bot replies, 1,000 responses covers roughly 125 conversations a month; at twelve replies it covers about 80. On the voice side, 100 minutes is somewhere around 30 to 50 booking calls at two to three minutes each. A single-location clinic, or one sub-account in a small agency, sits comfortably inside Growth. A sub-account that answers every inbound text all day will pass 1,000 replies within a couple of weeks, and Unlimited at $97 becomes the predictable line on the invoice.

Pay per use is cheaper than the plan price suggests on the right model. HighLevel's own example, a conversation using 100,000 input tokens and 25,000 output tokens on a model priced at $1.25 and $10 per million, comes to about 38 cents. A short SMS booking thread on a cheaper model lands well under a cent per reply. Variance is the risk: long transcripts, fat knowledge base chunks and wordy replies all push the token count up, so the bill tracks conversation length instead of seats.

Two limits are worth writing down before you promise anything to a client. No native option collects payment during the booking flow, so deposits happen before the call or through a separate link. And GoHighLevel's pricing page lists a 14-day trial, with some partner links giving new accounts 30 days; neither figure has anything to do with CloseBot's trial terms.

## CloseBot's side of the ledger

CloseBot is a separate application that connects a HighLevel sub-account over OAuth and listens to eligible conversations on the channels you authorise. GoHighLevel stays the CRM. The calendar, contacts, pipelines and workflows are still HighLevel's, which is why the integration takes minutes rather than a development ticket.

Inside CloseBot an agent is built from three parts: a Source, which is the connected sub-account; a Persona; and a Job Flow, which carries the qualification and the booking. The Job Flow is where CloseBot differs from a single prompt. You can branch, attach tools and control what the agent does at each step, and the underlying model is a wrapper on Gemini, Anthropic or OpenAI rather than a single fixed provider.

The tools are what most agencies end up paying for. CloseBot writes tags back to the HighLevel contact, and tags can fire workflows you already built. It has an email tool that actually sends the email when a contact asks for one, even mid-conversation on Instagram or Facebook, which is a small thing that protects the credibility of everything else the agent says. Conversation summaries and transcripts get written to the CRM, so the business owner sees what was discussed without opening the thread. There is also an AI-off tag that keeps a contact out of AI job flows while the tag is present, which is the cleanest way to handle someone who has asked for a human permanently.

Billing runs on messages rather than seats. On the free plan you get 100 messages a month at no cost and pay $0.08 per message beyond that. Business plans carry a 500-message ceiling that you can raise for a higher monthly fee, and overage costs 2x per message out of a wallet. Agency plans pay $0.012 per message and re-bill at any markup, with client wallets funded through your own Stripe account, so the margin stays yours.

👉 [Check the current Business and Agency tiers](https://closebot.com/plans?fpr=li87)

## Test four conversations before a lead sees the bot

An hour of testing catches most of what goes wrong later. Send the bot four messages as if you were a customer.

1. **The easy booking.** Ask for an appointment, take the first time offered, and confirm the appointment landed on the right calendar with the right contact attached.
2. **The awkward time.** Ask for a slot outside your hours or inside your minimum notice. The agent should offer real openings and never invent one.
3. **The question first.** Ask about price or service area before booking. The answer has to come from the knowledge base, and the conversation has to come back to the booking afterwards.
4. **The human request.** Ask for a person. The handoff should happen immediately, with a task or notification waiting for your team.

Then check what the customer actually receives: the confirmation text, the confirmation email, both reminders, and the pipeline entry. A booking that never reaches the pipeline is a booking nobody follows up on.

## Five ways bookings break

These are the failures that show up again and again, and most of them are configuration problems rather than model problems.

**Text and voice pointed at two calendars.** Two agents, two calendars, one double-booked slot. Point both at the same calendar.

**No buffers or minimum notice.** The agent follows the calendar settings exactly. If the calendar allows a booking ten minutes from now, the agent will offer it, and you will be the one calling the customer to move it.

**Too many qualifying questions.** Two or three is the working range, and four is the ceiling. Every extra question gives the lead another reason to close the tab. Anything else belongs in an intake form linked from the confirmation message.

**No route to a person.** Some leads will not book with an AI, and a fast handoff saves them. Without one, those leads simply leave.

**Nobody reads the transcripts.** Read them weekly and fix the instructions wherever the agent hesitated. A thin knowledge base is the most common root cause behind a bot that stalls on a simple question, and no prompt rewrite fixes missing content.

## Compliance, briefly

US business texting needs A2P 10DLC registration, which in HighLevel lives under Settings, then Phone System, then Trust Center. In February 2024 the FCC ruled that calls made with AI-generated voices count as "artificial" under the Telephone Consumer Protection Act, which brings consent rules into play for outbound calling. Only message or call people who agreed to hear from you, and always leave a visible way to reach a human. That is the whole of it; the rest is a conversation with a lawyer if you operate at volume.

## Questions that come up

**Is Conversation AI included in my GoHighLevel plan?** No. It bills per token, or through AI Employee Growth at $50 or Unlimited at $97 per sub-account.

**Can the AI take a deposit?** Not inside the booking flow on the native path, and CloseBot does not change that. Send a payment link before or after the booking.

**Does CloseBot need GoHighLevel?** It needs a Source to talk to. HighLevel and HubSpot are the native integrations, and a custom source is possible.

**What happens when I hit my CloseBot ceiling?** On the free plan you pay $0.08 per message over 100. On a business plan, overage draws from your wallet at 2x the per-message rate.

## Which one to buy

Native Conversation AI and Voice AI make sense when one calendar covers the sub-account, text and DMs carry most of the conversation, you want the booking to sit inside the same workflow builder as everything else, and $50 per sub-account fits the margin you are working with. That describes a lot of local service businesses, and for them the native setter is a reasonable purchase rather than a compromise.

CloseBot makes sense when the agent has to route between calendars or locations, when qualification runs past three questions and needs branches, when you want tags and CRM summaries without building the plumbing yourself, or when you sell the agent to clients and need a per-message cost you can mark up.

Before you pay either one, confirm two numbers. Which calendar the agent writes to, and whether that calendar has buffers and minimum notice set, because that setting decides how many bad appointments you create in week one. And how many messages or replies a normal month actually uses, because that figure tells you whether Growth, Unlimited or a per-message plan is the cheaper line on the invoice.

👉 [Start on CloseBot's free plan and see how far 100 messages gets you](https://app.closebot.com/a?fpr=li87)
