---
story_id: story_e931e90c
title: Wizz Air Data Leak Deepens Aviation Cyberattack Scrutiny
date: '2026-12-17T13:41:00Z'
meta_description: Wizz Air confirmed a data leak after a cyberattack, days after Ryanair.
  The cases intensify scrutiny of cybersecurity across the aviation sector.
slug: wizz-air-data-leak-aviation-cyberattack-scrutiny
read_time_minutes: 7
word_count: 1320
tags:
- Wizz Air
- Ryanair
- cybersecurity
- data breach
- aviation
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Wizz Air Data Leak Deepens Aviation Cyberattack Scrutiny

Hungarian low-cost carrier Wizz Air has confirmed a cybersecurity incident affecting customer accounts, disclosing that an unauthorised third party accessed the email addresses linked to wizzair.com accounts — and, according to [RTBF](https://www.rtbf.be/article/cyberattaque-apres-ryanair-wizz-air-aussi-touchee-par-une-fuite-de-donnees-11829150), the string of characters corresponding to customers' account passwords.

The disclosure, made to affected customers in the early hours of Saturday 12 December, came days after rival Ryanair reported its own cyberattack and has intensified scrutiny of cybersecurity practices across the aviation sector. Wizz Air says the intrusion occurred on 10 December, that payment-card data was not accessed, and that it moved immediately to secure the affected system and notify the competent authorities.

## What Wizz Air disclosed

According to RTBF, Wizz Air told customers it had identified a security incident targeting customer accounts and had immediately taken steps to end it. The airline said it had contacted the competent authorities to inform them of the breach and had suspended updates to its systems in order to closely monitor its online infrastructure and guard against further attacks.

Wizz Air's own notification, as reported by the Hungarian business outlet Portfolio, is more specific: the unauthorised third party gained access to the email address linked to the wizzair.com account and to the one-way mathematical digest of the password — the so-called password hash. The company said the password itself was not accessed, and that payment-card details were not affected. Trade outlet FlightGlobal likewise reported that password hashes, rather than plaintext passwords, were exposed.

That distinction matters. Password hashes are stored cryptographic representations of a password rather than the password itself; their exposure is a real risk, particularly if the underlying hashing was weak or unsalted, but it is materially different from the leak of plaintext credentials. Wizz Air has not disclosed how many accounts were affected, nor the hashing algorithm involved.

Wizz Air has advised customers to change their wizzair.com account passwords immediately, recommending strong, unique passwords of 12 to 16 characters. It also warned customers to be alert to phishing emails, phone calls and SMS messages purporting to come from Wizz Air or other trusted third parties, stressing that it never asks for passwords or payment and bank details by email or phone. The airline said it notified Hungary's National Authority for Data Protection and Freedom of Information (NAIH).

## The breaches behind the headlines

Wizz Air's incident is being reported alongside a larger, separate breach with a different origin. Ryanair confirmed on 11 December that around 500,000 passengers had their names, contact details and booking reference numbers exposed in a breach that occurred within the systems of London-based payments processor APEXX Global. Ryanair said its own IT systems were not affected, that it was notifying all affected customers, and that APEXX was not processing any Ryanair payments pending full resolution of the incident.

Two other carriers were caught up in the same APEXX episode. UK leisure airline Jet2 reported around 75,000 customers affected, of whom 23 also had payment data accessed — Jet2 said it had contacted all 23 and notified the UK's Information Commissioner's Office. Virgin Atlantic reported a much smaller exposure, with the airline attributing the limited impact to APEXX processing less than 1% of its total transactions. APEXX's client list also reportedly includes the fashion retailer ASOS and the travel company TUI.

A fifth carrier, LOT Polish Airlines, disclosed a third and unrelated incident. Its parent group, Polska Grupa Lotnicza, said in a 12 December statement that a cyberattack had hit an external supplier operating PLL LOT's claims and complaints systems, and that attackers had used login credentials stolen directly from that provider to gain unauthorised access to part of the carrier's data. The group said its security systems detected the threat and blocked access immediately. It added that Ryanair, Wizz Air and Jet2 had reported separate, LOT-unrelated incidents the same day.

## Three incidents, not one

A careful reading of the available reporting suggests that what has often been described as a single wave of airline breaches is in fact three distinct episodes: the APEXX payments-processor breach affecting Ryanair, Jet2 and Virgin Atlantic; Wizz Air's own customer-account incident; and LOT's claims-provider incident.

On current public evidence, there is nothing linking Wizz Air's attacker to the APEXX breach, and no public source has attributed any of the incidents to a named state actor or criminal group. FlightGlobal described three separate cyberattacks, and Polska Grupa Lotnicza explicitly called the incidents unrelated.

That clarity is not universal. A public advisory issued by the Croatian national CERT on 14 December listed Wizz Air among the carriers affected by the APEXX Global incident — a classification that conflicts with the trade reporting and with the Polish group's statement. The discrepancy remains unresolved, and readers should treat the grouping of Wizz Air under the APEXX heading with caution until it is clarified. Nor should the widely quoted figure of more than 575,000 affected passengers be read as including Wizz Air: that total aggregates Ryanair, Jet2 and Virgin Atlantic, and Wizz Air has disclosed no numbers.

## A sector under sustained pressure

The frequency of these incidents reflects a wider trend. FlightGlobal, citing a 2025 SESAR report drawing on Eurocontrol data, reported that cyberattacks targeting aviation increased by almost 600% between 2020 and 2024. A European Commission report published in July 2026 counted roughly 9,200 cyber incidents affecting aviation organisations worldwide in 2025. IATA has described aviation as an attractive target for cyber threat, and FlightGlobal cited 2026 research by the cybersecurity firm Bridewell finding that US aviation organisations lost an average of $1.4 million to cyberattacks over a recent 12-month period.

A recurring theme in the official and trade coverage is that the largest of these breaches did not strike an airline's own systems directly. In both the APEXX and LOT cases, the attackers came through external vendors — a payments processor and a claims-system provider. This is the supply-chain risk that aviation shares with many other industries, and it is a vulnerability that broadens as airlines outsource more of their operations. Virgin Atlantic's explanation — that APEXX handles less than 1% of its transactions — illustrates how exposure scales with a vendor's share of traffic.

The incidents also landed during a dense period of cyberattacks across Europe and beyond in December 2026, encompassing retailers, financial platforms, a health provider and government bodies, and culminating in the UK government publicly attributing a separate June 2026 attack on UK energy infrastructure to Russia's FSB Centre 16. No such attribution has been made for any of the airline incidents.

There is precedent for the vendor-driven pattern: in October 2026, a data breach at the Spanish reservations-software provider Amadeus exposed the details of around 53,000 Cathay Pacific bookings, around 92,000 Japan Airlines customers and an undisclosed number of Asiana Airlines passengers.

## What to watch

Several questions remain open. Whether Wizz Air's incident was genuinely separate from the APEXX breach — as FlightGlobal and Polska Grupa Lotnicza maintain, but as the Croatian CERT advisory appeared to contradict — may be clarified by Wizz Air, NAIH or CERT.hr itself. How many Wizz Air accounts were affected, and how strong the exposed password hashes were, will shape the real risk to customers.

Regulatory follow-up is another live thread. Under GDPR, EU data controllers must notify the relevant supervisory authority within 72 hours of becoming aware of a breach where it poses a risk, and inform affected individuals where there is high risk. Wizz Air has informed NAIH and Jet2 has informed the UK's ICO; any formal investigation or enforcement action would be a natural next step.

For now, the operational picture is limited: no confirmed flight cancellations or service outages have been tied to any of the three incidents. But the concentration of attacks on the sector's third-party vendors — and the frequency with which they are occurring — looks set to keep aviation cybersecurity under scrutiny well beyond the festive season.
