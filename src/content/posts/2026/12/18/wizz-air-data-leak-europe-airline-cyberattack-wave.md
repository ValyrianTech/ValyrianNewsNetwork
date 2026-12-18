---
story_id: story_178e4a6f
title: Wizz Air Leak Deepens Europe's Airline Cyberattack Wave
date: '2026-12-18T14:05:00Z'
meta_description: Wizz Air's account breach follows a separate payment-vendor hack
  at Ryanair, Jet2 and Virgin Atlantic, as European airline data leaks mount.
slug: wizz-air-data-leak-europe-airline-cyberattack-wave
read_time_minutes: 5
word_count: 969
tags:
- Wizz Air
- Ryanair
- data breach
- cybersecurity
- European airlines
- International
categories:
- Technology
- Europe
style: formal_news
draft: false
---
# Wizz Air Leak Deepens Europe's Airline Cyberattack Wave

Hungarian low-cost carrier Wizz Air has warned customers that an unauthorised party accessed their account email addresses and password hashes, days after Ryanair disclosed a separate breach affecting some 500,000 passengers. The two incidents are unrelated in origin, but together they have exposed personal data on more than 575,000 travellers and focused attention on the security of the outsourced systems airlines rely on, [RTBF](https://www.rtbf.be/article/cyberattaque-apres-ryanair-wizz-air-aussi-touchee-par-une-fuite-de-donnees-11829150) reported.

Wizz Air said the intrusion was detected on 10 December and that it moved immediately to secure the affected system, stop the unauthorised access and carry out system updates. It said bank card details were not affected, and that it had notified the competent authorities, including Hungary's data protection authority, NAIH, according to [Portfolio.hu](https://www.portfolio.hu/uzlet/20261212/rendkivuli-figyelmeztetest-adott-ki-a-wizz-air-883200).

## Two different breaches, one difficult week

The two disclosures are frequently grouped together, but they differ in both scale and mechanism.

The larger event centres on APEXX Global, a London-headquartered payment orchestration provider that routes online transactions between airlines, payment gateways and card acquirers. According to [the Guardian](https://www.theguardian.com/business/2026/dec/11/ryanair-data-breach-exposes-details-of-half-a-million-passengers), Ryanair said the breach affected the "names, contact details and booking reference numbers, but no payment information of approximately 500,000 Ryanair passengers."

The airline stressed that "this incident occurred within APEXX's systems and did not affect Ryanair's own IT systems," and that APEXX was not processing any Ryanair payments pending a full resolution of the incident. Ryanair said it had notified the data protection authorities and was implementing measures to protect bookings from unauthorised interference.

[Jet2](https://www.cnbc.com/2026/12/12/data-breaches-hit-european-budget-airlines-including-ryanair-wizz-air.html) said the same breach at APEXX affected about 75,000 of its customers, including 23 whose payment details were accessed — the only confirmed loss of payment information in the incident. Virgin Atlantic said roughly 100 of its customers were affected and that no payment information was compromised, noting that APEXX processes less than 1% of its total transactions.

## A different kind of intrusion at Wizz Air

Wizz Air's incident is a separate, account-level compromise rather than a failure in a supplier's payment pipeline. In its notification to customers, quoted by [SecurityAffairs](https://securityaffairs.com/205338/data-breach/ryanair-wasnt-alone-wizz-air-and-jet2-confirm-data-breaches.html), the airline said that on 10 December it identified that an unauthorised third party had accessed the email address linked to the customer's wizzair.com account "and a string of characters generated from your password by a one-way mathematical process (known as a 'password hash'), not the password itself."

Wizz Air did not disclose how many accounts were affected. It advised customers to change their passwords — recommending strong, unique passwords of 12 to 16 characters — and to be alert to phishing emails, SMS messages and phone calls that appear to come from the airline, warning that it never requests passwords or payment data by email or telephone.

There is a technical caveat in the airline's reassurance. As SecurityAffairs noted, the real-world risk of an exposed password hash depends on the hashing algorithm used, how it was configured, and whether each hash carried a unique salt — details Wizz Air has not published. An attacker holding hashes can attempt to crack them offline, and if customers reused the same password on other services, a successful recovery could expose those accounts too.

## An industry pattern of third-party exposure

The airline incidents fit a wider pattern in aviation, where critical systems are outsourced to a small number of specialised vendors. [AviationNews.eu](https://aviationnews.eu/news/2026/12/european-airlines-hit-by-third-party-data-breaches-linked-to-payment-provider-apexx/) noted that Wizz Air's disclosure and a separate breach at LOT Polish Airlines' parent company, Polish Aviation Group, were unrelated to the APEXX event, describing them as distinct third-party security incidents surfacing over the same weekend.

That distinction matters. A single compromised vendor can reach many clients at once, as the APEXX case shows, while an account-level intrusion at a single carrier is narrower but still sensitive. APEXX said it had "recently identified a security incident affecting part of our systems," which it said was quickly contained, and that its service was operating normally again, CNBC reported. The company could not be reached for comment outside business hours, and it was unclear who was responsible.

## A wave that is not slowing

The timing is in keeping with an unusually dense period of cyber intrusions across UK and European businesses. Britain's Information Commissioner's Office (ICO) told [the Guardian](https://www.theguardian.com/technology/2026/dec/18/britain-100-cyber-attacks-a-week) it was receiving reports of more than 100 cyber-attacks a week affecting people's personal information, with 3,270 incidents reported in the first nine months of 2026 — almost surpassing the whole of 2025 with a quarter still to be counted. The ICO recorded 1,371 incidents in July to September alone, the highest quarterly figure since it began tracking the numbers in 2019.

"People trust organisations to protect their personal information and senior leaders must understand the threat, invest in appropriate safeguards and be ready to act once an attack happens," Ian Hulme, the ICO's group director of cyber, said. "Cyber-attacks are escalating in scale and frequency, and no organisation can afford to assume it will fall victim to attack."

## What to watch next

Several questions remain open. Neither APEXX nor the airlines have attributed the intrusions, and no threat actor has claimed responsibility. Wizz Air has not said how many accounts were affected, nor disclosed the hashing configuration that would determine how crackable the exposed hashes are. It also remains unexplained how, in the APEXX incident, the payment details of 23 Jet2 customers were accessed when the broader breach involved contact data and booking references.

For now, the immediate clinical advice is straightforward: travellers who are unsure whether they were affected should change their wizzair.com password, avoid reusing passwords across services, watch for phishing attempts that reference booking details, and treat any request for payment or login information arriving by email or call with suspicion. Whether the wave produces a lasting change in how airlines vet their payment and claims vendors is the question regulators are likely to press next.
