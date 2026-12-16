---
story_id: story_ba8fd172
title: Azure Outage Lasts 11 Hours, Grounding IndiGo Flights
date: '2026-12-16T05:44:00Z'
meta_description: A multi-region Azure Storage failure traced to a rogue host agent
  ran for 11 hours on Dec 13-14, forcing IndiGo to cancel nearly 300 flights in India.
slug: azure-outage-11-hours-indigo-flights-cancelled
read_time_minutes: 6
word_count: 1112
tags:
- Microsoft Azure
- cloud outage
- IndiGo
- India aviation
- Azure Storage
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Azure Outage Lasts 11 Hours, Grounding IndiGo Flights

Microsoft's Azure cloud platform suffered a multi-region storage outage that ran for roughly 11 hours between 13 and 14 December, an incident the company traced to a malfunctioning software agent inside its storage servers — and one that cascaded into India's largest airline, forcing the cancellation of nearly 300 IndiGo flights.

The incident, tracked by Microsoft as YG6T-SK8 and titled "Azure Storage experiencing issues across multiple regions," began around 17:20 UTC on 13 December and was marked mitigated at 04:30 UTC on 14 December, according to [Microsoft's Azure status history](https://azure.status.microsoft/en-us/status/history/). Microsoft said the fault affected only "a subset of Azure Storage infrastructure across multiple regions" — not every Azure resource in those regions — but that dependent services were dragged down with it.

"Affected customers experienced failed storage operations, increased latency, and intermittent availability," Microsoft wrote in its incident report, adding that "other Azure services that depend on the impacted storage infrastructure, including virtual machines and database services, also experienced disruption."

## A software agent at the centre of the failure

Microsoft traced the failure to its Host Agent, known as RDAgent, the software that manages the servers behind Azure Storage. In its status updates, the company said the agent was "unexpectedly terminating or refusing to start," leaving affected servers unable to process storage requests. Microsoft reported "indications of memory corruption" within the agent and said the underlying cause remained under investigation.

The company moved to contain the spread by suspending deployment activity across its standard deployment systems at 19:20 UTC, after which the rate of new server failures stabilised. Based on that timing, Microsoft said the failures "may be associated with a recent software or configuration change," which it did not name.

Recovery proved slower than Microsoft's own engineers expected. The response team validated a manual procedure — clearing the Host Agent's internal state, restarting it, and resetting server health — and applied it to about 7 percent of affected storage scale units before automating and distributing it more widely. According to [Ars Technica](https://arstechnica.com/gadgets/2026/12/microsoft-cloud-reliability-woes-continue-with-11-hour-azure-outage/), Microsoft's summary recorded a gap of three hours and 35 minutes between validating the procedure and the automated rollout. The company acknowledged the delay: "Initial challenges with recovery tooling and permissions delayed broader automation, while we continued restoring affected infrastructure manually."

Microsoft was emphatic that this was not an attack. Its initial investigation found "no evidence that this incident was caused by a cybersecurity event," and a spokesperson told [CNBC](https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html) that the company had identified the cause, stopped its spread and was restoring services. "This is not a cyberattack and customer data is not at risk of being lost," the spokesperson said.

## IndiGo's check-in systems go dark

The most visible casualty was outside the technology sector. IndiGo, which holds nearly 65 percent of India's domestic aviation market and runs its digital bookings, airport check-in and AI chatbots on Azure, saw its reservation and check-in systems fail around midnight local time. According to India's Ministry of Civil Aviation, the systems were restored at about 6:00 am and stable by 6:30 am, after which the airline resumed normal check-in — though flight operations were not expected to normalise until late in the day.

IndiGo cancelled nearly 300 flights scheduled for Monday, 14 December. The airline's own cancellation page listed 293 flights, all dated 14 December and spanning domestic routes across 68 airports, according to a [ShiftDelete.Net](https://shiftdelete.net/en/azure-storage-outage-indigo-flights-cancelled) count. Delhi was hardest hit, with 92 flights on the cancellation list, followed by Mumbai, Hyderabad, Kolkata, Bengaluru and Chennai.

The human toll was substantial. As [The Indian Express](https://indianexpress.com/article/india/indigo-flights-cancelled-delayed-global-microsoft-azure-outage-refund-rescheduling-11004561/) reported, India's civil aviation ministry estimated that 51,264 passengers were affected, of whom 31,134 were rebooked on alternative flights and 3,497 opted for refunds. The airline was working to resolve issues for the remaining passengers.

India's aviation ministry confirmed the link publicly, saying on X that "a Microsoft Azure service disruption affecting IndiGo's systems has led to some flights being rescheduled or cancelled." The ministry said it was monitoring the situation "round the clock" and coordinating with the airline and airports. IndiGo, meanwhile, said its systems were back online and services were "gradually stabilizing," offering full refunds or free rebooking on the same route. Some Indian airports reverted to manual check-in and handwritten boarding passes while systems were down.

## A reliability reckoning, one month after "Code Red"

The outage arrived barely a month after a November 12 Microsoft 365 outage that disrupted Outlook, Teams and other services worldwide. That incident prompted internal Microsoft "Code Red" memos calling for an overhaul of the company's incident and engineering response — faster recovery mechanisms, geographic traffic partitioning, and a one-hour recovery goal for major incidents.

That one-hour target applied to the Microsoft 365 organisation, a separate division from the Azure Storage infrastructure that failed this time. Still, Azure's roughly 11-hour duration lay bare the distance between Microsoft's stated reliability ambitions and the reality of a recovery that was slowed by tooling and permissions problems.

Analysts note that the blast radius of such failures is no longer confined to the cloud. "Storage failures can cascade into reservations, logistics and payments, even in businesses far removed from the technology sector," [MetaAdvisor](https://metaadvisor.eu/news/microsoft-azure-outage-air-travel/) wrote in its analysis, adding that "multiple regions operated by one provider do not necessarily protect against a shared software failure" — a pointed observation given that Azure's multi-region architecture was precisely what was meant to prevent an event like this.

For IndiGo, the disruption landed on top of a turbulent year for Indian aviation, with pilot rest-time rule changes, the Iran war's fuel-price shock and struggles at rivals all straining the sector. India's civil aviation regulator had, just days before the outage, issued an advisory directing airlines to strengthen contingency plans for IT system outages — a document that now reads as eerily prescient.

## What's next

Microsoft said a preliminary Post Incident Review would be available within 72 hours of mitigation, though no final PIR had been published as of 14-15 December. Its final summary no longer references the Host Agent, leaving the memory-corruption theory — and the unnamed configuration change suspected of triggering it — as a working hypothesis rather than a confirmed finding.

The open questions are substantial: which regions and how many customers were affected; what software change introduced the fault; and why recovery automation and permissions took hours to align. For the thousands of passengers whose plans were rearranged on 14 December, and for the businesses that now run their operations atop a single provider's cloud, those answers matter more than the status page's colour.

Microsoft's own "Code Red" goal of a one-hour recovery for major incidents remains, for now, an aspiration. This outage took eleven.
