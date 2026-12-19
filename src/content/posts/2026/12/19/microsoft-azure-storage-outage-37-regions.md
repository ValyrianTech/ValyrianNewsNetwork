---
story_id: story_adee319b
title: Microsoft Azure Outage Lasts 11 Hours Across 37 Regions
date: '2026-12-19T05:50:00Z'
meta_description: A failed internal component knocked out Azure Storage across 37
  regions, grounding 287 IndiGo flights. Microsoft says no cyberattack is suspected.
slug: microsoft-azure-storage-outage-37-regions
read_time_minutes: 6
word_count: 1057
tags:
- Microsoft
- Azure
- Cloud Computing
- Outage
- IndiGo
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Microsoft Azure Outage Lasts 11 Hours Across 37 Regions

Microsoft's Azure cloud platform suffered a global outage that disabled core storage infrastructure and a dozen dependent services across 37 regions on six continents, an incident that lasted roughly 11 hours and forced India's largest airline to cancel 287 flights. Microsoft said its preliminary analysis found no evidence of a cybersecurity event, attributing the failure instead to a flaw in one of its own internal software components.

The disruption began at approximately 17:30 UTC on Sunday, 13 December 2026, and service was not declared broadly restored until about 04:30 UTC on Monday, according to Microsoft's own [Azure status history](https://azure.status.microsoft/en-us/status/history/). Chinese-language reporting from [The Paper](https://www.thepaper.cn/newsDetail_forward_34693339) put the outage at more than eight hours as of its publication on Monday morning, when service had still not fully returned.

## What broke, and why

Microsoft traced the failure to a Host Agent called "RDAgent," the software that manages the physical servers behind Azure Storage. According to [The Register](https://www.theregister.com/off-prem/2026/12/13/microsofts-latest-outage-is-mostly-over/5316267), Microsoft said the component "is unexpectedly terminating or failing to start, causing affected servers to enter an unhealthy state and become unavailable to serve storage requests."

The company reported "indications of memory corruption within the Host Agent" and pointed to a recent software or configuration change that likely introduced a bug. As a precaution, Microsoft paused all deployment activity and said the rate of new server failures had stabilized. The Register's blunt summary of the sequence: "We broke our own cloud while trying to upgrade it."

On the security question, Microsoft was unambiguous. "Our initial analysis has found no evidence of a cybersecurity event," the company said.

## The blast radius

By 22:00 UTC on Sunday, Microsoft's status page listed at least a dozen services as inaccessible: Azure Backup, Azure Container Registry, Azure Cosmos DB, Azure Data Explorer, Azure SQL Database, Event Hubs, Key Vault, Logic Apps, Service Bus, Virtual Machines, Virtual Machine Scale Sets and Web Apps. Additional reporting added Azure Database for PostgreSQL and MySQL, Azure Databricks, and Storage Accounts to the list.

Because storage sits at the lowest layer of cloud architecture, a single-point failure propagates rapidly up the dependency chain — backups, databases, application hosting and messaging services have little buffer.

Recovery proceeded in stages. Microsoft said roughly 50% of impacted virtual machines had been restored by 00:50 UTC on Monday and about 80% by 01:31 UTC, alongside steady improvement in SQL Database and MySQL, as [Digital Trends](https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/) reported. The company later acknowledged that a small number of storage "stamps" required manual fixing, and that some resources and dependent services would continue to see residual impact.

"We have seen significant recovery across the impacted services and consider this incident to be broadly mitigated," Microsoft said in its update. A company spokesperson added: "We know how disruptive this is and are working urgently to resolve it." The spokesperson also said customer data was not at risk.

## IndiGo's ground stop

The most visible consequence fell on India, where IndiGo's passenger check-in systems run on Azure. The airline posted a travel advisory on 13 December warning of "ongoing technical issues arising from the global Microsoft service outage" and said it was adjusting its flight schedule to minimize inconvenience.

By Monday morning the adjustment had become far more than a tweak. India's civil aviation ministry said cancellations accounted for about 12% of IndiGo's 2,253 scheduled flights, and [The Guardian](https://www.theguardian.com/technology/2026/dec/14/microsoft-outages-cancel-india-flights-disrupt-europe-services) reported the figure at 287 flights, with FlightAware logging 812 IndiGo flights delayed. IndiGo accounts for nearly two-thirds of India's domestic passenger traffic and, together with the Air India group, controls more than 90% of the market.

Passengers were stranded at Delhi and Mumbai, the country's two busiest hubs. "My luggage is stuck somewhere, and I cannot switch to another airline … I just want to get home," one passenger at Delhi airport said in a video posted by the news agency ANI.

The timing was particularly awkward for regulators. India's aviation regulator had advised all airlines as recently as 10 December to put in place alternative systems to ensure business continuity in the event of an IT outage, the ministry said.

## A separate problem in Europe

Alongside the Azure Storage incident, Microsoft reported "network-level issues" affecting its 365 services — Word, Teams, PowerPoint and Outlook — in western Europe on Monday. Microsoft said it was investigating the root cause and scope of that disruption, which The Guardian distinguished as a separate matter from the Azure outage.

## A pattern, not a one-off

The December incident is the latest entry in a bad year for Microsoft's uptime record. In November 2026, a global Microsoft 365 outage disrupted customers in more than 70 countries, affecting hospitals, police forces and government offices in the UK and beyond, as [The Guardian reported at the time](https://www.theguardian.com/technology/2026/nov/13/microsoft-outage-outlook-teams-word-excel-reports). Microsoft's final post-incident report on that failure described a July defect in its gateway server configuration that, combined with a failover and reduced capacity, brought down Exchange Online; at the worst point, more than 80% of North American gateway servers were unresponsive, [The Register reported](https://www.theregister.com/saas/2026/11/23/microsoft-mega-outage-report-reveals-testing-gaps-and-emails-that-never-arrived/5311656). Separately, [NeoTeo](https://www.neoteo.com/en/nadellas-resilience-pledge-after-microsoft-365-outage), citing the agency EFE, attributed to Microsoft executive Charles Lamanna an explanation of a latent defect in a gateway update coinciding with increased gateway load and a further loss of nearly 14% of gateway capacity.

At Microsoft Ignite on 17 November, CEO Satya Nadella acknowledged that Microsoft had work to do on resilience and committed the company to learning and continuous improvement — but he set no measurable reliability target or deadline. The Register also counted a September bad update that broke Microsoft hybrid clouds and an October code change that broke the Exchange Admin Center.

## What to watch

Microsoft has published a preliminary post-incident review under the tracking ID YG6T-SK8, but the definitive root-cause analysis — and whether a specific code change will be publicly identified — is still pending. Two open questions matter most for customers.

The first is whether Nadella's November pledge will be converted into a measurable reliability commitment. A general promise sets a direction; a published target with a timetable would give enterprises a benchmark to hold the company to. The second is concentration risk. Many large companies spread workloads across multiple cloud providers, but others rely on a single one for simplicity — and IndiGo's experience shows how quickly that simplicity can become a single point of failure for an entire operation.
