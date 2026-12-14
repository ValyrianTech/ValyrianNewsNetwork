---
story_id: story_88ace694
title: Microsoft Azure Outage Cripples Cloud Services Worldwide
date: '2026-12-14T05:21:00Z'
meta_description: A faulty Microsoft Azure storage change triggered an 11-hour global
  outage across six continents, disrupting cloud services and grounding IndiGo flights.
slug: microsoft-azure-global-outage-eleven-hours
read_time_minutes: 5
word_count: 864
tags:
- Microsoft Azure
- cloud outage
- IndiGo
- cybersecurity
- technology
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Microsoft Azure Outage Cripples Cloud Services Worldwide

A faulty software update in Microsoft's Azure cloud platform knocked out storage and more than a dozen dependent services across dozens of regions worldwide for roughly 11 hours this weekend, cascading into cancelled flights and renewed doubts about the resilience of the internet's biggest infrastructure providers.

The disruption began at approximately 17:30 UTC on Sunday, 13 December, according to Microsoft's [Azure status history](https://azure.status.microsoft/en-us/status/history/), which records normal service being restored at 04:30 UTC on 14 December. The company attributed the failure to a glitch in Azure Storage's "Host Agent" software and said its initial analysis found no evidence of a cyberattack.

![Microsoft Azure Services Outage illustration (Cyber Security News)](https://cybersecuritynews.com/wp-content/uploads/2026/12/Microsoft-Azure-Services-Outage.webp)

## A self-inflicted failure

The root of the incident was RDAgent, the component that manages the underlying servers supporting Azure Storage. According to [The Register](https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-time-azure-storage-and-a-dozen-downstream-services/5316267), the agent was "unexpectedly terminating or failing to start, causing affected servers to enter an unhealthy state and become unavailable to serve storage requests."

Microsoft said it found "indications of memory corruption within the Host Agent" and suspects a recent software or configuration change introduced the bug. The company had not confirmed a definitive root cause at the time of reporting. In effect, as The Register put it, Microsoft "broke its own cloud while trying to upgrade it."

Because so many Azure services lean on storage as a foundation, the fault rippled outward. At least a dozen services were rendered inaccessible, including Azure Virtual Machines, Virtual Machine Scale Sets, Azure SQL Database, Azure Cosmos DB, Azure Key Vault, Azure Service Bus, Azure Logic Apps, Azure Backup, Azure Container Registry, Azure Data Explorer, Event Hubs, and Web Apps.

## Six continents, dozens of regions

The geographic reach was sweeping. According to [Beinsure](https://beinsure.com/news/microsoft-azure-outage-disrupts-cloud-services-across-six-continents/), the outage affected infrastructure across North America, South America, Europe, Asia, Africa and Australia — with warnings posted in every Azure location except China. Reporting indicated at least 37 Azure regions were affected.

The timing fell at an especially awkward moment for many businesses: during Sunday business hours in the Americas, Sunday evening across Europe and the Middle East, and just before the Monday working week in Asia-Pacific.

Recovery proceeded in stages. By 00:50 UTC on 14 December, Microsoft reported that roughly 50% of affected virtual machines had recovered in the preceding 45 minutes; by 01:31 UTC that figure had climbed to about 80%. Microsoft later said more than 99.99% of affected VMs had recovered. Its engineers paused new deployments to stabilize the rate of fresh server failures, then validated and applied a recovery procedure that restored servers without a full reboot.

## Real-world fallout: 281 IndiGo flights cancelled

The outage's most visible consequence played out in India, where IndiGo — the country's largest airline — saw its systems disrupted and cancelled hundreds of flights. According to the [Times of India](https://timesofindia.indiatimes.com/india/indigo-cancels-269-flights-delhi-route-worst-affected-see-full-list-of-flight-cancellations/articleshow/136713334.cms), 281 flights scheduled for 14 December were cancelled, with Delhi the worst-affected airport at 90 flights, followed by Mumbai (53), Kolkata (46), Hyderabad (43) and Bengaluru (42).

Affected passengers were offered a full refund or a free change of travel date on the same route. India's Ministry of Civil Aviation said it was monitoring the situation and coordinating with the airline and airports to assist travellers — scrutiny that landed just days after the country's aviation regulator had issued an advisory urging airlines to strengthen IT backups and prepare manual check-in plans for exactly this kind of disruption.

## Resilience questions — and a data-loss warning

Beyond the immediate disruption, the episode renewed scrutiny of hyperscalers' reliability claims. Microsoft warned customers that unplanned regional failovers carry a risk of data loss, because replication between geographic regions happens asynchronously — meaning recent changes may not have reached a secondary region before the failure. Several secondary and paired regions were themselves affected, so failover did not always restore service.

Zone-redundant storage, which replicates synchronously within a single region, offered better protection against individual zone failures but could not guarantee uninterrupted access during a wider infrastructure incident.

The incident is the latest in a string of self-inflicted Microsoft outages in 2026. A major Microsoft 365 disruption in mid-November lasted nearly 24 hours, an October code change broke the Exchange Admin Center, and a bad update in late September disrupted hybrid clouds and VPNs. The Register noted that AWS and Google have similarly pushed disruptive code into production, undercutting the industry's promise of superior resilience versus customer-managed infrastructure.

## What to watch

Several questions remain open. Microsoft has not yet published a full post-incident review detailing the exact configuration change behind the RDAgent memory corruption, nor an assessment of the incident's financial impact on customers or its own service-credit obligations. It is also unclear whether any customers suffered permanent data loss from unplanned failovers, or whether regulators — particularly in India, given the aviation fallout — will open formal reviews.

What is clear is that a single faulty component in one layer of a cloud stack can still surface as failures across dozens of nominally independent services on six continents. For organisations that have bet their operations on a handful of hyperscale providers, this weekend offered a familiar but uncomfortable reminder: the cloud is only as resilient as its weakest update.
