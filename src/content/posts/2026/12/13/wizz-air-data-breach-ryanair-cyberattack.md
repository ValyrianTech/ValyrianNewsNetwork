---
story_id: story_05419373
title: Wizz Air Hit by Data Breach After Ryanair Cyberattack
date: '2026-12-13T13:42:00Z'
meta_description: Wizz Air disclosed a data breach affecting customer accounts days
  after a separate attack on Ryanair exposed data from 500,000 passengers.
slug: wizz-air-data-breach-ryanair-cyberattack
read_time_minutes: 5
word_count: 989
tags:
- Wizz Air
- Ryanair
- data breach
- cybersecurity
- aviation
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Wizz Air Hit by Data Breach After Ryanair Cyberattack

Wizz Air has become the latest European airline to disclose a data breach, days after Irish low-cost rival Ryanair revealed that roughly 500,000 passengers had personal data stolen through a third-party payment processor. The twin disclosures, reported alongside a separate breach at UK carrier Jet2, have thrust cybersecurity in the aviation sector into the spotlight and raised fresh questions about how the industry guards passenger data.

Wizz Air said it identified unauthorised access to several customer accounts on its own website on 10 December, exposing email addresses and "password hashes" but not passwords or payment card details. The Hungary-based carrier stressed that its incident was not connected to the attack that hit Ryanair and Jet2.

## A cluster of incidents, but not a single cause

The breaches reported over the weekend of 11–12 December span two distinct causes, a distinction that is easily lost in the flurry of headlines.

The larger of the two centres on APEXX, a London-headquartered payment processor. According to [CNBC](https://www.cnbc.com/2026/12/12/data-breaches-hit-european-budget-airlines-including-ryanair-wizz-air.html), Ryanair said the theft involved passenger names, contact details and booking references, but no payment information, with approximately 500,000 passengers affected. Jet2 said about 75,000 of its customers were caught up in the same APEXX breach, including 23 whose payment details were accessed. Virgin Atlantic later said roughly 100 of its customers were affected, though no payment information was compromised.

"This incident occurred within APEXX's systems and did not affect Ryanair's own IT systems," Ryanair said, adding that it was "notifying all affected customers and implementing measures to protect these bookings from unauthorised interference." Ryanair said APEXX was not processing its payments while the incident was investigated, and that it had notified data protection authorities.

The Wizz Air breach is a different matter entirely. The airline told customers it had found that an unauthorised third party had accessed email addresses and password hashes tied to wizzair.com accounts. A Wizz Air spokesperson said the carrier "acted immediately to secure the affected system and stop the unauthorised access."

## Why a password hash still matters

The reassurance that passwords were not stolen in plain text may understate the risk, according to technical analysis published by [SecurityAffairs](https://securityaffairs.com/205338/data-breach/ryanair-wasnt-alone-wizz-air-and-jet2-confirm-data-breaches.html). In its notification to customers, Wizz Air explained that the exposed data included "a string of characters generated from your password by a one-way mathematical process (known as a 'password hash'), not the password itself."

SecurityAffairs noted that the true risk depends on how those hashes were generated and protected. Wizz Air has not disclosed which hashing algorithm it used, how it was configured, or whether unique salts were in place. An attacker who obtains password hashes can attempt to crack them offline, testing large numbers of possible passwords without ever interacting with the airline's systems. The feasibility depends on the algorithm, its configuration and the strength of the original passwords—and if customers reused a password elsewhere, a recovered credential could expose other accounts.

Without those technical details, SecurityAffairs argued, Wizz Air's assurance that passwords themselves were not accessed does not provide enough information to assess the actual risk. The airline has not said how many accounts were affected.

## A growing wave of airline breaches

The incidents are the latest in a string of data breaches at airlines and their vendors. In October, a breach at Spanish reservations-software provider Amadeus involved about 53,000 bookings at Cathay Pacific and 92,000 customers at Japan Airlines; South Korea's Asiana Airlines was also affected but did not disclose how many passengers were impacted. Over the same weekend, an external service provider handling claims for LOT Polish Airlines was hit by a cyberattack, according to the airline's parent company, Polish Aviation Group.

The pattern illustrates two persistent vulnerabilities in the sector: concentration risk at third-party vendors, where a single breach cascades across multiple carriers, and direct exposure of customer-facing accounts at the airlines themselves. The APEXX and Amadeus episodes both show how a compromise at one supplier can ripple across the industry, while the Wizz Air case shows the separate danger of attackers targeting airlines' own login systems.

UK hotel group Premier Inn, owned by Whitbread, said it was investigating an online security incident involving unauthorised access to guest booking information, with no payment card details accessed.

## Phishing risk and a seasonal squeeze

The breaches landed during the busy Christmas travel season, heightening customer concern. Wizz Air warned affected customers to expect phishing emails, calls or text messages that appear to come from the company, [Index.hu reported](https://index.hu/kulfold/2026/12/12/wizz-air-ryanair-jet2-adatszivargas-adatvedelemi-incidens/). The airline said customers should not click links or attachments and stressed that it never asks for passwords or payment data via SMS or email. It advised affected customers to change their wizzair.com passwords and to change them elsewhere if reused.

Wizz Air notified the relevant authorities and, according to SecurityAffairs, paused system upgrades so it could monitor its systems and guard against a repeat. The multi-jurisdictional nature of the incidents—spanning Ireland, Hungary and the UK—means several data protection regulators could become involved, consistent with GDPR and UK GDPR obligations.

## What to watch

Several questions remain open. It is still unclear who was behind the attacks, and no attribution had been made as of reporting. How many Wizz Air accounts were compromised, and which hashing algorithm and safeguards the airline used, remain undisclosed—the central unknowns for gauging the real exposure of affected customers.

For regulators, the test will be whether the Irish Data Protection Commission, Hungary's NAIH and the UK's Information Commissioner's Office open formal investigations, and whether GDPR fines follow. For APEXX, the priority is establishing its full exposure and remediation timeline, and whether more airlines or clients are affected.

For passengers, the practical advice is unchanged: treat unexpected messages purporting to come from an airline with suspicion, and change any password that may have been reused across services. The weekend's disclosures make clear that in aviation's increasingly digital supply chain, the weakest link is rarely confined to a single company.
