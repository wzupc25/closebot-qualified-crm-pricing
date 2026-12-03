# CloseBot vs Qualified: which one fits your CRM, what each actually costs, and is the $64 Core plan enough? (Full plan table + the two billing traps)

CloseBot is $0 on the free plan, $64 a month on Core, custom-priced on Growth, works only in the text channels your CRM already runs, and never places a phone call. Qualified, the inbound platform Salesforce bought in April 2026, publishes no prices at all: three plans, every one of them quote-only.

The search "closebot vs qualified" usually means one of two things. Either you're weighing CloseBot against Qualified.com, or you're asking whether CloseBot can actually qualify a lead rather than just chat at it. Both get answered here, along with the plan numbers, the billing split that decides which version you buy, and the setups where neither tool earns its fee.

> **Quick pick:** on HighLevel or HubSpot with leads going cold in the inbox, Core at $64/month (up to 100,000 AI replies, unlimited team seats, 7-day trial) is the plan that fits. Testing on a small list? Stay on the free 100 replies until you've seen the agent handle your offer. Reselling to clients? The agency version bills $0.012 per message and you can rebill it. 👉 [Check the current CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)

## Every CloseBot plan on the pricing page

| Plan | Price | AI replies and seats | What else you get | Get started |
| --- | --- | --- | --- | --- |
| Free | $0, always free | 100 AI replies, 1 team seat, unlimited AI agents | Custom dashboards, full agent builder | [Open a free CloseBot account](https://app.closebot.com/a?fpr=li87) |
| Core | $64/month USD | Up to 100,000 AI replies, unlimited team seats | Advanced agent actions, 24/7 human support; the agency version adds a white-label portal and rebilling | [Start the 7-day Core trial](https://app.closebot.com/a?fpr=li87) |
| Growth | Custom quote | Set with sales | HIPAA compliance, quarterly audits, priority uptime and support, advanced analytics | [Ask about Growth pricing](https://app.closebot.com/a?fpr=li87) |

Usage sits outside that grid and it's where people get caught. The plans page splits it two ways: agency accounts pay $0.012 per message and can rebill that to clients, while business plans carry no per-message cost and cover overage through a wallet balance. Paid plans run month to month after a 7-day trial, CloseBot's FAQ states there are no refunds, and the monthly/annual toggle on the plans page doesn't display an annual price.

## What "qualified" means in this search, and which one you are

Two different things share the word.

**Qualified.com** is an inbound pipeline platform built around an AI SDR agent called Piper. It handles chat, voice, video and email, identifies and routes website visitors, qualifies them on firmographics and intent, and books meetings. Salesforce completed its acquisition of the company in April 2026, and the product is built natively on Salesforce, with integrations to Salesforce CRM and 20+ go-to-market systems.

**Qualified leads** are the other reading, and for most small teams it's the one that matters. The question becomes whether an AI agent can ask your qualifying questions, survive "how much does this cost", and put a real meeting on a calendar without a human babysitting it.

The dividing line: if your stack runs on Salesforce and your bottleneck is a high-traffic website full of anonymous visitors, you're shopping in Qualified's category. If your leads already sit in HighLevel or HubSpot and nobody answers them fast enough, that's CloseBot's territory, and the price is on the page instead of behind a demo.

## CloseBot vs Qualified.com, side by side

|  | CloseBot | Qualified |
| --- | --- | --- |
| **How you pay** | Published platform fee ($0 / $64 / custom), plus $0.012 per message on agency accounts | Quote-only, three plans, monthly caps on web sessions and active email contacts |
| **Published price** | Yes, Core at $64/month | None; Premier, Enterprise and Ultimate all say contact us |
| **Channels** | Text only: SMS, email, web chat, Facebook Messenger, Instagram DM, WhatsApp, whatever your CRM supports | Chat, voice, video and email through its AI SDR agent |
| **CRM base** | HighLevel, LeadConnector and HubSpot native; webhook for everything else | Built natively on Salesforce, 20+ GTM integrations |
| **Entry allowance** | 100 free AI replies; 100,000 on Core | 250,000 monthly web sessions and 2,500 monthly active email contacts on Premier |
| **Best fit** | Agencies and small businesses already paying for a CRM | Salesforce teams with heavy inbound traffic and a sales-led motion |

The allowance floor is the number to sit with. Premier starts at 250,000 monthly web sessions. A site doing 4,000 sessions a month would be buying capacity it will never use, and it can't find out the price without a sales call. Enterprise moves to 2 million sessions and 10,000 email contacts; Ultimate to 5 million sessions, multiple agent profiles and a dedicated IP.

## What CloseBot does well, and the three limits that decide fit

Inside a conversation, the agent node reasons before it replies, then acts with real tools: pulling calendar availability, booking, cancelling and rescheduling, writing CRM fields, adding tags in HighLevel or lists in HubSpot, sending email, and calling outside systems through a custom tool. You can run it on OpenAI, Anthropic, Gemini, Grok or DeepSeek, with automatic fallback when a provider goes down.

Reply timing is adjustable per persona, which matters more than it sounds. Default is seconds. Realistic sits at 20 to 45 seconds, Slow at 45 to 90, Random between 5 and 120, or a fixed delay you pick. Each job flow supports up to four follow-up cadences with their own timing and instructions, and the agent can move a lead between them based on behaviour. The rules reset the moment a lead replies, and follow-ups respect the source's availability windows, so nobody gets a text at 2am or on a Sunday. Inbound replies run around the clock.

Timezone handling uses the contact's timezone in your CRM and falls back to the source's. If the calendar has no open slots or doesn't respond, the agent tags the contact so you know to step in.

Three limits decide whether any of that helps you:

**It doesn't make calls.** CloseBot's own FAQ says it plainly: CloseBot is a text sales agent. If your leads phone in and go to voicemail at night, this tool doesn't fix that. You run a voice provider alongside it and save transcripts to contact fields for CloseBot to read.

**Conversational rescheduling is off by default.** It has to be switched on in Job Flow Settings before the agent will move an existing appointment. Cancel and reschedule are also available as tools on an agent node. Leave the setting alone and your AI will book meetings but never fix a conflict.

**It runs on channels your CRM already owns.** CloseBot doesn't connect SMS or Instagram itself, so there's nothing to re-authorise per channel, but you also can't add a channel your CRM doesn't support. The upside is setup time; the constraint is real if you're on a CRM with thin channel coverage.

Database reactivation is where this earns its keep fastest, because the list already knows who you are. CloseBot's published case material includes an agency that handed first replies to the agent and cut manual setter work by roughly 90%. Cold lists produce more hostile replies, so build an aggression branch before you fire at a dormant database.

## Which plan fits which situation

**Free, $0.** 100 AI replies, one seat, unlimited agents. Enough to load your offer, run a real conversation and see whether the qualifying questions land. If you're handling more than a handful of live leads a day, you'll burn through 100 replies in a week.

**Core, $64/month.** Up to 100,000 AI replies, unlimited team seats, advanced agent actions, 24/7 human support. This is the plan for a business or an agency running one to a few dozen client accounts, where the volume is conversational rather than enterprise-scale. 👉 [See what the $64 Core plan includes before you commit](https://app.closebot.com/a?fpr=li87)

**Agency version, $0.012 per message.** Built for resellers: white-label client portal, clients can log in to their own dashboard, add users and upload knowledge base material, and you rebill the usage. If you bill clients for software, the per-message model is the one that lets you mark it up. If you don't, it's the one that sends your costs up with volume.

**Growth, custom.** HIPAA compliance, quarterly audits, priority uptime and support, advanced analytics. Regulated verticals go here. Everyone else is paying for guarantees they won't test.

**Who shouldn't buy any of it:** businesses whose leads arrive by phone, teams with no CRM and no plan to get one, and anyone expecting the bot to source new contacts. CloseBot brings no contact data and doesn't prospect. It answers, qualifies and books the leads you already paid to acquire.

## If you'd rather pay per qualified lead

CloseBot charges whether or not a lead converts. Some tools flip that.

| Tool | Pricing | Model | Note |
| --- | --- | --- | --- |
| Fin for Sales | $9.99 per qualified lead | Outcome-based; you define what "qualified" means | Turnkey: import docs, help centre, PDFs, website. 45+ languages, SOC 2 Type II, ISO 42001, ISO 27001, HIPAA |
| QualifyLoop | Free Starter (200 AI conversations/month), Growth $99/month, Business $349/month | Flat monthly, all features on every tier | Reverse-IP identification of anonymous visitors, books to Google Calendar mid-chat, HubSpot and Salesforce sync |

Run the arithmetic on your own funnel. Say you get 150 inbound leads a month and 40% meet your criteria: 60 qualified leads at $9.99 is about $599 a month, against $64 for Core covering far more conversations than you'll have. At that volume the monthly fee wins comfortably. Flip the numbers to a B2B offer with a five-figure contract value and 20 qualified leads a month, and $200 in per-lead fees against pipeline worth six figures reads differently, plus you pay nothing for the junk.

The threshold isn't the price of either tool. It's what a qualified lead is worth to you, multiplied by how many you actually get.

## The real first-year cost, and four things that surprise buyers

Core runs **$768 for twelve months**, paid monthly, with no published annual discount to lower it. Budget that number rather than the monthly one.

Four things the plans page doesn't lead with:

1. **There's no refund.** The 7-day trial is your only exit. Test with your actual offer and your actual calendar inside those seven days, not with a template.
2. **The free plan is 100 replies, not 100 conversations.** Long qualification flows eat replies faster than you'd guess.
3. **Agency and business billing are two different products.** $0.012 per message versus no per-message fee. Pick the wrong track and volume quietly costs you money every month.
4. **Growth has no public price.** If HIPAA compliance is a requirement, you can't budget from the site.

Qualified's pricing opacity works the same way in reverse: the plan caps are public, the cost isn't, so the comparison only closes after a sales conversation.

## Before you order

Match the tool to where your leads actually are. Leads filling forms in HighLevel or HubSpot and waiting hours for a reply: CloseBot Core at $64/month, with the free plan first if you want proof. Agencies billing clients for software: the agency version at $0.012 per message, rebilled. Salesforce shop with a high-traffic site and anonymous visitors to identify: Qualified's category, and expect a quote rather than a price. Low volume with high contract values: a per-qualified-lead model will usually cost less than any monthly fee.

Two things to confirm before you pay. First, that text is enough: if a meaningful share of your leads call, budget a voice tool alongside CloseBot rather than instead of it. Second, whether you need HIPAA, because that's a Growth conversation and not a $64 one.

👉 [Compare the CloseBot plans and start the 7-day trial](https://app.closebot.com/a?fpr=li87)
