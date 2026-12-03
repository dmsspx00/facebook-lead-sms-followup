# Automated SMS follow up for Facebook leads: what to send first, when the second text should go out, what the plans cost, and which limits stop delivery

Send the first SMS within a few minutes of the Facebook Lead Ads submission, a second one two to four hours later, and a third the next day with a booking link. That three-touch sequence is the minimum most teams need. A single instant text gets read. It often does not get a reply.

One operator running Facebook leads in GoHighLevel reported that replies started after the second contact. That is the practical argument for the delay and the follow-up, not just the first message.

The case for SMS is strong. Gartner puts SMS open rates as high as **98%**, against roughly 20% for email. A Harvard Business Review study of more than a million sales leads found that firms trying to contact a lead within an hour were nearly **seven times** as likely to qualify it as firms that waited even one hour longer. Speed gets you the open. The second and third message get you the conversation.

CloseBot is one way to run that conversation. It is an AI text sales agent that replies, qualifies, follows up on a cadence, and books appointments through the channels your CRM already owns. It is not a standalone SMS gateway, and it does not make phone calls. That distinction decides whether it fits your stack.

> **Quick view:** CloseBot lists three plans. Free is for testing with 100 messages a month. Business is the production plan for one business, with message costs included up to the plan limit. Agency is for agencies that want white-label, re-billing, and unlimited seats. CloseBot splits cost between a base plan and message usage, and V2 requires your own OpenAI or Anthropic API key, so the subscription is not the whole bill. 👉 [Check CloseBot’s current plans and message pricing](https://closebot.com/plans?fpr=li87)

## CloseBot plans at a glance

CloseBot currently lists three plans: Free, Business and Agency. The table separates the verified message pricing from the base subscription, which you should confirm at checkout.

| Plan | What it includes | Message pricing | Base subscription and billing | Get started |
| --- | --- | --- | --- | --- |
| **Free** | A custom agent with no fee or commitment, 100 messages a month included | **$0.08 per message** after the 100-message cap | **$0** base, monthly billing, own AI API key required | [ Start with the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | Production plan for one business, native HubSpot and HighLevel integration, included message allowance, wallet-based overage protection | Message costs included in the plan price up to your limit, then overage applies | Base fee plus included messages, monthly billing, confirm the current base price at checkout, own AI API key required | [ See the Business plan](https://closebot.com/plans?fpr=li87) |
| **Agency** | White-label client portal, re-billing of costs, unlimited team seats, unlimited training uploads, up to 100k AI replies | **$0.012 per message** on the plans page, while the docs list **$0.006** | Base fee plus message usage, monthly billing, confirm the current base price at checkout, own AI API key required | [ Open the Agency monthly checkout](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two cost notes matter before you compare the rows.

CloseBot V2 requires that you use your own API key for providers such as OpenAI or Anthropic. CloseBot does not cover those token costs. That is a separate variable cost from the message pricing in the table.

The Agency rate also conflicts between two CloseBot pages. The plans page says **$0.012 per message**. The documentation says **$0.006 per message**. The plans page is the newer of the two pages reviewed, but the difference is large enough to ask support before you build a margin model for client work.

## The follow-up sequence: first text, second text, third text

The sequence should start within minutes of the form submission, then add space between touches. A workable default looks like this:

1. **Immediate confirmation, within a few minutes.** Confirm what the lead asked about and ask for a time. No link in this first message.
2. **Second text, two to four hours later.** Check whether the first message was seen. Offer to send times or answer a question.
3. **Third text, the next day.** Give a specific next step, usually a calendar link or a direct question about availability.
4. **Optional fourth touch, two or three days later.** Use this only if the lead has not replied and your offer is still relevant.

The timing is not arbitrary. People fill in lead forms at odd hours, including late at night. A message that reads well at 11pm is better than a message that sounds like a morning sales call. Zapier’s staged SMS template goes further and delays the send until the next allowed business-hours window. That is a sensible pattern for phone-heavy sales teams.

The second touch is where many sequences earn their keep. If your tool only sends one instant SMS, you are relying on the lead to reply to the first message. Some will. Many will not. The operator who saw replies after the second contact is describing a common pattern, not an unusual edge case.

## What to write, and what not to ask for

The first text should confirm the form submission and ask for a time, not dump a link. Keep it short enough to read on a lock screen.

**First message, immediate:**
“Hi {first name}, this is {business}. You asked about {form name} on Facebook. What is the best time to talk today?”

**Second message, a few hours later:**
“Hi {first name}, just checking you saw my note about {form name}. Want me to send a few times, or do you have a question first?”

**Third message, next day:**
“Hi {first name}, I have openings on {day}. You can grab one here: {calendar link}. If none work, tell me a time.”

Personalization does not need to be elaborate. A first name plus the form name or Facebook Page name is usually enough. It confirms who is texting and why. CloseBot’s CRM integration can pull contact fields, and other tools use tokens such as first name, last name, form name, page name and phone number.

Match the call to action to the tool’s reply capability. If your SMS tool does not receive replies, do not write “reply YES” or “text me back.” LeadSync’s autoresponders, for example, do not receive replies, so its templates cannot ask for one. CloseBot does handle replies and can route a positive response into a booking or CRM update.

## How CloseBot fits Facebook Lead Ads, and where it stops

CloseBot is not a standalone SMS gateway. It works through the CRM you already use.

Its native CRM integrations are HubSpot and HighLevel. A Facebook Lead Ads form has to land in one of those CRMs first. CloseBot then works in the text channels that CRM already supports, typically SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp. It does not reconnect those channels itself. If your CRM has no SMS channel, or your Facebook leads never reach the CRM, CloseBot cannot fix that.

Inside a job flow, CloseBot can run up to four follow-up cadences. Each cadence can have its own timing and its own instructions. The agent can switch a lead between cadences based on how the lead behaves, reset the cadence when the lead replies, and respect the source’s follow-up windows so nobody gets a message at 2am or on a Sunday.

It can also check calendar availability, offer times, book, cancel and reschedule appointments, update CRM fields, add tags, send email and call outside systems through custom tools. It does not make phone calls. If you need voice, CloseBot runs alongside a voice tool rather than replacing it.

Those capabilities are more than an SMS autoresponder. They also set the bar for the plan. If you only need one immediate confirmation, you are paying a sales agent to do a job a lightweight SMS tool can do. If you need the agent to answer questions, qualify and book, the extra cost can be justified. 👉 [See whether the Business plan fits your CRM setup](https://closebot.com/plans?fpr=li87)

## The real cost at 1,000 leads a month

At 1,000 leads a month and three texts per lead, message volume is 3,000.

On the Free plan, 100 messages are included. The other 2,900 cost **$0.08 each**, or **$232** in message charges. Add AI provider tokens and whatever your CRM charges for SMS.

On Agency, 3,000 messages at **$0.012** come to **$36**. At the documentation’s **$0.006**, the same volume is **$18**. Add the Agency base subscription and your CRM’s SMS cost.

On Business, message costs are included up to the plan limit. If 3,000 messages fit inside the allowance, the base subscription is the main CloseBot charge. If you go over, the wallet-based overage protection kicks in. That is why the Business allowance matters more than the per-message rate for most single businesses.

Long SMS can split into segments. CloseBot says one message equals one segment unless you use the Agent Node, which bills token costs instead and can charge more segments per message. Ask support how your templates are counted before you model 3,000 messages.

G2 reviewers mention two consistent friction points. Pricing is described as expensive, particularly for new agencies and when running multiple bots, with 10 mentions. There is also a learning curve, with 10 mentions. Some reviewers report the agent can time out and human support can be slow. That does not disqualify CloseBot for a team that needs AI qualification, but it is a reason to prove one agent before committing to Agency. 👉 [Compare CloseBot’s plans against your monthly message volume](https://closebot.com/plans?fpr=li87)

## What simpler builds look like

Three simpler builds are worth understanding before you pay for an AI agent.

**A native SMS autoresponder.** LeadSync is the clearest reference for one immediate text. SMS autoresponders are available on its Business, Marketer and Agency plans. Every account includes 10 free SMS credits, extra credits cost **$5 per 100**, or **5 cents per text**, and plans start at **$24/mo**. Credits expire at the end of each month. It sends within a couple of minutes, but it does not receive replies, has no delivery tracking, usually shows a US sender number, and supports more than 30 countries with Singapore excluded. It also warns that carriers filter messages containing URLs, so keep links out of the first text.

**Zapier plus an SMS app.** Zapier’s staged SMS template captures first name, raw phone and submission time, formats the phone to E.164, finds or creates a contact row, delays until business hours, sends the SMS, then logs the status and timestamp. It works, but you pay for Zapier tasks plus the SMS app, and you maintain the Zap.

**A CRM workflow.** A GoHighLevel workflow can use Facebook Lead Form Submission as the trigger, send an immediate SMS, wait a few hours, send two or three follow-ups, include a calendar link, notify the team and test with a dummy lead. One operator reported that replies started after the second contact, which is the practical argument for the Wait step. ActiveCampaign plus D7 SMS adds a reply branch: a positive reply creates a deal or task and notifies sales, while no reply continues the nurture sequence.

## Deliverability and consent rules that decide whether the text arrives

Consent and sender reputation decide whether the text arrives, not the copy alone.

Put a clear SMS consent checkbox and a privacy policy link on the Facebook lead form. The consent language should state that messages are automated, how often they arrive, that data rates may apply, and how to opt out. SleekFlow’s lead-form guidance is explicit about this, and it is the right standard even if your tool is more permissive.

Identify the business in the first message. A first name plus the Page or form name does that without a long introduction. Honor opt-outs across every channel, not only SMS. If a lead asks you to stop, remove them from follow-up promptly.

Watch the clock. Autoresponders send when the lead submits, and people fill in forms at odd hours. Write the first message so it reads fine at 11pm, and save the phone call for business hours. CloseBot can respect follow-up windows, but you have to set them.

One message is an acknowledgement. Ten is a campaign. If you plan recurring marketing texts beyond the initial follow-up, you need marketing consent under local rules such as TCPA in the US or the Spam Act in Australia.

Avoid links in the first SMS. Carriers often filter messages containing URLs. If you must include a link, test it on your own phone first. Check the sender number and country coverage before you buy. LeadSync’s limits are a useful warning: US sender number, 30-plus countries, Singapore unsupported, no delivery tracking. CloseBot relies on your CRM’s SMS channel, so the country and sender limits are your CRM’s limits, not CloseBot’s.

## Who should not buy CloseBot

CloseBot is a poor fit in four cases.

1. **Your lead form only collects email.** No phone number means no SMS.
2. **You do not use HubSpot or HighLevel, and your CRM has no supported text channel.** CloseBot does not replace the channel.
3. **You need voice calls.** CloseBot does not make calls.
4. **You only want one immediate confirmation and no replies.** A native SMS autoresponder is cheaper and simpler. LeadSync at $24/mo is the reference.

A fifth case is a team that wants a simple two-step sequence and already has a CRM workflow. GoHighLevel or Zapier may be enough. CloseBot earns its fee when the agent has to answer questions, qualify and book.

## How to choose before checkout

Choose by the job, not by the longest feature list.

- **One immediate text, no reply handling, no booking:** a native SMS autoresponder. LeadSync’s $24/mo and 5 cents per text is the reference.
- **Two or three texts plus a booking link, and you already run HighLevel or HubSpot:** a CRM workflow may be enough. If you want the agent to answer questions and qualify, use CloseBot Business.
- **Two-way AI qualification, calendar booking, CRM updates and multiple cadences:** CloseBot Business.
- **White-label and re-billing:** CloseBot Agency.

Before you pay, confirm two things. First, your CRM’s SMS channel supports the countries your leads are in and the sender ID they will see. Second, the all-in monthly cost: base subscription, included messages, overage rate and AI token cost.

If those are clear, the plan choice is usually obvious. 👉 [Compare CloseBot’s plans and start with the one that matches your volume](https://closebot.com/plans?fpr=li87)
