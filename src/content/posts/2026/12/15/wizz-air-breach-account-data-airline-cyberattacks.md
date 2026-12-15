---
story_id: story_9b4babca
title: Wizz Air Breach Exposes Data as Airline Cyberattacks Mount
date: '2026-12-15T13:29:00Z'
meta_description: Wizz Air says email addresses and password hashes were exposed after
  Ryanair, Jet2 and LOT were hit in a growing wave of airline cyberattacks.
slug: wizz-air-breach-account-data-airline-cyberattacks
read_time_minutes: 6
word_count: 1021
tags:
- Wizz Air
- data breach
- cybersecurity
- airlines
- GDPR
- International
categories:
- Technology
- International
style: formal_news
draft: false
---
# Wizz Air Breach Exposes Data as Airline Cyberattacks Mount

Wizz Air has disclosed that an unauthorised third party accessed customer account data on its website, making the Hungarian low-cost carrier the latest European airline to report a breach in an unusually dense wave of cyberattacks this month. The airline said the intruder reached email addresses and password hashes for an undisclosed number of WIZZ Accounts, detected on 10 December and made public two days later, according to [CNBC](https://www.cnbc.com/2026/12/12/data-breaches-hit-european-budget-airlines-including-ryanair-wizz-air.html).

Wizz Air stressed that plaintext passwords and payment card details were not exposed, and said it "acted immediately to secure the affected system and stop the unauthorised access." The airline is notifying affected customers directly and has reported the incident to Hungary's National Authority for Data Protection and Freedom of Information (NAIH), its lead regulator under the EU's General Data Protection Regulation.

## A Separate Incident, Often Confused

The Wizz Air breach is a distinct event from a larger, simultaneous data leak centred on London-based payment processor APEXX Global. That incident affected roughly 500,000 Ryanair passengers and about 75,000 Jet2 customers — a combined figure of some 575,000 travellers, as reported by the [BBC](https://www.bbc.co.uk/news/articles/cwgkl47djn35o). Nothing in the public record confirms a link between the Wizz Air intrusion and the APEXX breach, and reporting that frames them as a single campaign is not supported by the available evidence.

In the APEXX case, Ryanair said exposed data included names, contact details and booking reference numbers, with no payment information compromised and the carrier's own IT systems unaffected. Jet2 said 23 of its customers had payment details accessed and that all had been contacted. Virgin Atlantic reported around 100 affected customers, according to [Reuters](https://www.reuters.com/technology/virgin-atlantic-says-around-100-customers-affected-by-payment-data-breach-ft-2026-12-12/).

APEXX said it had identified a "security incident affecting part of our systems" and that it had been "quickly contained," bringing in independent cybersecurity specialists. [Sky News](https://news.sky.com/story/half-a-million-ryanair-passengers-hit-by-data-breach-13622764) and other outlets reported the combined toll.

## Why Password Hashes Still Matter

Although password hashes — cryptographic representations of passwords rather than the passwords themselves — are less damaging than plaintext credentials, their exposure is not benign. Depending on the hashing algorithm, the configuration and the strength of a user's password, attackers can attempt to crack hashes offline, then reuse recovered credentials across other services through credential-stuffing. Wizz Air has not disclosed which algorithm was used, leaving the practical risk difficult to assess publicly.

An email address paired with a password hash is also a potent basis for phishing. That danger is amplified by timing: the disclosure landed days before peak Christmas travel, when passengers are actively managing bookings and may respond quickly to urgent-looking flight or refund notifications. Wizz Air had already warned customers in late November about fraudsters impersonating the airline with fake tickets, vouchers and refunds, as [Ynet News](https://www.ynetnews.com/article/s1u00fg5xqg) reported.

"Sadly we now live in a world where that information does matter," David Knott, a former UK government chief technology officer, told the [Guardian](https://www.theguardian.com/technology/2026/dec/12/premier-inn-gumtree-jet2-cyber-attacks). "The more data an attacker has about you, the more convincing they can make that kind of attack."

## Risk Concentrated in Third-Party Vendors

The APEXX episode illustrates a wider structural concern: security risk increasingly resides in shared technology suppliers rather than in airlines' own systems. Ryanair said the incident "occurred within APEXX's systems and did not affect Ryanair's own IT systems." APEXX processed less than 1% of Virgin Atlantic's transactions, yet that small share was enough to become a point of failure.

The same pattern appeared elsewhere. Polish Aviation Group, the parent of LOT Polish Airlines, confirmed a separate cyberattack through an external provider handling customer claims, in which attackers obtained provider login credentials and accessed some LOT data, according to [Reuters](https://www.reuters.com/legal/litigation/lot-polish-airlines-external-service-provider-hit-by-cyberattack-pgl-says-2026-12-12/). Two months earlier, a breach at reservations software provider Amadeus had already exposed bookings at Cathay Pacific and Japan Airlines — reinforcing the lesson that an airline can be secure while its supplier is not.

## A Dense December Wave

The Wizz Air and APEXX incidents are part of a strikingly broad cluster of December breaches spanning aviation, retail, hospitality and government. Premier Inn, Gumtree and Nestlé have reported incidents, alongside Hargreaves Lansdown, Travis Perkins and Tesco's Whoosh delivery service, the Guardian reported. Beyond Europe, Singapore's Changi airport was hit in an incident involving roughly 1.7 million passengers, and Australia Post and Woolworths reported breaches. The UK's Department for Work and Pensions suffered disruption in November.

For budget airlines specifically, the exposure reflects a business model built on high volume, thin margins and heavy outsourcing of payments, check-in and reservations — plus large, fast-growing customer databases that make attractive targets. The concentration of those functions in a handful of vendors raises the cost of a single failure.

## Regulatory Scrutiny Ahead

Under GDPR, companies must notify their supervisory authority within 72 hours of becoming aware of a personal data breach where risk applies, and inform affected individuals where the risk is high. Reports to NAIH, the UK's Information Commissioner's Office and Poland's UODO have all been referenced, but the public record does not establish the exact timing or content of those notifications.

Wizz Air's silence on the number of affected accounts, the attack vector and the hashing algorithm is likely to draw questions from regulators and security analysts alike. Investors, for their part, appeared to weigh relative exposure: Wizz Air and Jet2 shares fell modestly on the day of the disclosures while Ryanair traded slightly higher after hours, reflecting an assessment that the APEXX breach sat outside its own systems.

## What to Watch

Several questions remain open: how many Wizz Air accounts were affected; what intrusion vector was used; whether any forensic link exists between the Wizz Air, APEXX and LOT incidents; and whether NAIH opens a formal inquiry or issues a fine. No actor has claimed responsibility for any of the breaches.

For passengers, the practical advice is straightforward: reset the Wizz Air password through the official app or website, change any reused passwords elsewhere, enable multi-factor authentication, and treat unsolicited "urgent" travel communications with suspicion. For the industry, the December wave is likely to sharpen pressure on supplier assurance, breach-notification timeliness and the segmentation of airline IT — and to shape 2027 policy on third-party cyber risk.
