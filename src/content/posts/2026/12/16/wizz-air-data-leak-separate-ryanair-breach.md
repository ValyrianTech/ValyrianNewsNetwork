---
story_id: story_138a6ec1
title: 'Wizz Air Data Leak: A Separate Breach, Not a Ryanair Sequel'
date: '2026-12-16T14:44:03Z'
meta_description: Wizz Air's account breach is not connected to the Ryanair-Jet2 data
  theft at payment firm Apexx, as a wave of cyberattacks hits airlines and travel.
slug: wizz-air-data-leak-separate-ryanair-breach
read_time_minutes: 6
word_count: 1122
tags:
- Wizz Air
- Ryanair
- data breach
- cybersecurity
- Apexx
- International
categories:
- Technology
- International
style: formal_news
draft: false
---
# Wizz Air Data Leak: A Separate Breach, Not a Ryanair Sequel

Hungarian low-cost carrier Wizz Air has disclosed a data breach affecting customer accounts on its website, a security incident that comes days after a much larger, unrelated leak at payment provider Apexx exposed the details of hundreds of thousands of Ryanair and Jet2 passengers. Wizz Air said it detected unauthorised access to its systems on 10 December and is notifying affected customers and regulators, urging password resets as the holiday travel season gets under way.

Although the incidents landed within a day of each other and have been widely reported together, security experts say they should not be conflated: the Ryanair and Jet2 breach occurred inside the systems of a third-party payment processor, while the Wizz Air intrusion struck the airline's own customer-account platform.

## What Wizz Air has disclosed

According to [RTBF](https://www.rtbf.be/article/cyberattaque-apres-ryanair-wizz-air-aussi-touchee-par-une-fuite-de-donnees-11829150), the Belgian public broadcaster, Wizz Air informed customers that it had identified a security incident targeting customer accounts and immediately took steps to stop it. The airline found that on 10 December an unauthorised third party had accessed the email addresses associated with customer accounts, along with the character strings corresponding to account passwords — the stored password hashes rather than the passwords themselves.

Wizz Air said it had notified the competent authorities and suspended updates to its systems in order to monitor its online infrastructure closely. It advised customers to update their passwords and to remain vigilant about emails or text messages appearing to come from the airline.

In a statement reported by the [BBC](https://www.bbc.co.uk/news/articles/cwgkl47djn35o), the airline said it "acted immediately to secure the affected system and stop the unauthorised access." Wizz Air has not disclosed how many accounts were affected, nor identified the attacker or the route by which the system was accessed.

A specialist analysis by UK cyber consultancy [CyPro](https://cypro.co.uk/insights/cyber-bulletins/wizz-air-data-breach-exposes-account-details/) explains that the exposed data consists of two categories: the email addresses registered to affected WIZZ Accounts, and the password hash values used to verify passwords. A password hash is a cryptographic representation of a password rather than the password itself; the protection it offers depends on the hashing algorithm, configuration and the strength of each customer's password, none of which Wizz Air has disclosed.

The airline says plaintext passwords and payment card details were not accessed, and it is contacting affected customers directly and notifying Hungary's data protection authority, NAIH.

## The Ryanair and Jet2 breach is a different incident

Confusion has arisen because the two stories reached the public at almost the same time. On 11 December, Ryanair confirmed a data breach at its third-party payment provider, Apexx, that affected the personal data of approximately 500,000 passengers, as [the Guardian](https://www.theguardian.com/business/2026/dec/11/ryanair-data-breach-exposes-details-of-half-a-million-passengers) reported. Compromised data included names, contact details and booking reference numbers — but no payment information — and Ryanair's own IT systems were not affected.

"This incident occurred within Apexx's systems and did not affect Ryanair's own IT systems," the airline said. Ryanair halted Apexx payment processing pending a full resolution and notified data protection authorities.

UK carrier Jet2 said the same Apexx breach involved limited personal data relating to approximately 75,000 of its customers, and that 23 customers had their payment details accessed, all of whom have been contacted. Virgin Atlantic said about 100 of its customers were affected, with no payment information compromised.

As [CNBC](https://www.cnbc.com/2026/12/12/data-breaches-hit-european-budget-airlines-including-ryanair-wizz-air.html) reported, the Apexx-related total across the airlines exceeds 575,000 passengers. But that figure does not apply to Wizz Air. CyPro is explicit on this point, stating that there is no confirmed connection between the Wizz Air breach and the Apexx incident, and that the 575,000 figure relates solely to the payment-processor compromise.

The distinction matters for anyone assessing their own risk: the two events exposed different kinds of data, through different systems, affecting different populations of customers.

## A wave of aviation and travel breaches

The incidents are the latest in a string of cyberattacks to hit the aviation and travel sector in recent weeks. As CNBC noted, an external service provider handling claims for LOT Polish Airlines was hit by a cyberattack, and in October a breach at Spanish reservations software provider Amadeus involved about 53,000 bookings at Cathay Pacific and 92,000 customers at Japan Airlines, with South Korea's Asiana Airlines also affected.

The contagion has spread well beyond airlines. The BBC reported that Australia's Woolworths and Australia Post suffered cyberattacks affecting millions of customers, that Singapore's Changi Airport said the personal data of about 1.7 million passengers had been stolen, and that food manufacturer Nestlé confirmed hackers had accessed some of its data. UK incidents involving Hargreaves Lansdown, Travis Perkins and Tesco's Whoosh delivery service were also reported in the same period.

Many of these cases share a common thread: compromise via trusted third-party providers — a payment processor here, a delivery partner or claims handler there — underscoring how concentrated supply chains can become single points of failure for customer data.

## Why it matters

Even a leak that does not expose payment cards or plaintext passwords can be weaponised. The combination of a known email address and an exposed password hash may be valuable to criminals if a weak password can be recovered, or if the same password has been reused on other services, enabling credential-stuffing attacks.

David Knott, the UK government's chief technology officer until last year, told the BBC that even when passwords or payment details are not compromised, breaches still increase risk, because con-artists can use seemingly trivial information to construct convincing scams.

"Sadly we now live in a world where that information does matter," he said. "The more data an attacker has about you, the more convincing they can make that kind of attack."

CyPro warns that exposed email addresses can help criminals craft convincing messages about flights, bookings, refunds or password resets — and that the timing may make such lures more effective because many customers are managing holiday travel and may act quickly on an apparently urgent notification. Wizz Air said it will never request passwords, payment details or banking information through unsolicited communications.

## What to watch

The most immediate risk is travel-themed phishing aimed at Wizz Air customers, and the airline's guidance is straightforward: change your WIZZ Account password directly through official channels, and treat any unexpected message as suspicious. For the broader industry, the open questions are who was responsible for each intrusion, how many Wizz Air accounts were affected, and whether regulators will open formal investigations.

For now, the clearest takeaway is one of precision: the Wizz Air and Apexx incidents should be understood as two separate breaches that happened to surface together — a reminder that in a crowded news cycle, the details of what was compromised, and by whom, matter as much as the headline.
