---
story_id: story_81a82231
title: Microsoft Azure Outage Hits 12 Services Worldwide
date: '2026-12-17T05:57:02Z'
meta_description: A faulty software change triggered a multi-region Azure Storage
  outage that disrupted flights in India and services across Europe.
slug: microsoft-azure-outage-12-services-worldwide
read_time_minutes: 6
word_count: 1013
tags:
- Microsoft
- Azure
- Cloud Computing
- Outage
- Technology
- International
categories:
- Technology
style: formal_news
draft: false
---
# Microsoft Azure Outage Hits 12 Services Worldwide

Microsoft's Azure cloud platform suffered a broad, multi-region outage beginning shortly after 17:30 UTC on 13 December, knocking out at least 12 core services and leaving some of the world's largest companies to manage the consequences. Microsoft attributed the failure to a faulty Host Agent for its storage infrastructure, and said its preliminary analysis found no evidence of a cyberattack.

The disruption was largely mitigated by approximately 04:30 UTC on 14 December, according to the company. In India, the country's largest airline cancelled 287 flights and affected more than 51,000 passengers.

## A Storage Failure With Wide Reach

From the first detection, Microsoft said it was tracking "an issue affecting a subset of Azure Storage infrastructure across multiple regions, resulting in some storage resources becoming unavailable and causing failures for customers accessing affected resources," according to its [status page](https://azure.status.microsoft/en-us/status/), as [The Register](https://www.theregister.com/off-prem/2026/12/13/microsofts-latest-outage-is-mostly-over/5316267) reported.

The list of affected services grew rapidly. By 22:00 UTC on 13 December, Microsoft's status page listed at least a dozen unavailable tools: Azure Backup, Azure Container Registry, Azure Cosmos DB, Azure Data Explorer, Azure SQL Database, Event Hubs, Key Vault, Logic Apps, Service Bus, Virtual Machines, Virtual Machine Scale Sets, and Web Apps.

The impact spanned every Azure location except China, per The Register, and Chinese outlet [The Paper](https://www.thepaper.cn/newsDetail_forward_34693339) reported that infrastructure in North America, South America, Europe, Asia, Africa, and Australia was affected, leaving customers unable to reach cloud storage, databases, virtual machines, and hosted applications.

## A Bug in Microsoft's Own House

Microsoft traced the immediate cause to a Host Agent called RDAgent, which manages the servers supporting Azure Storage. The component was "unexpectedly terminating or failing to start, causing affected servers to enter an unhealthy state and become unavailable to serve storage requests," the company said.

Engineers also spotted "indications of memory corruption within the Host Agent" and suspected a bug introduced by a recent software or configuration change. As [Interesting Engineering](https://interestingengineering.com/culture/microsoft-azure-outage-hits-cloud-services) described it, Microsoft halted further deployments once the number of newly failing servers stopped increasing, then built and automated a recovery procedure capable of repairing the agent and restoring servers without rebooting them.

Microsoft attempted to temper the damage. A spokesperson said customer data was not at risk and that engineers were working urgently. "We've restored services following an Azure Storage outage that affected some customers," the spokesperson told [The Guardian](https://www.theguardian.com/technology/2026/dec/14/microsoft-outages-cancel-india-flights-disrupt-europe-services).

The most consequential downstream impact was in civil aviation. India's IndiGo, whose reservation and check-in systems run on Azure, cancelled 287 of 2,253 scheduled flights for 14 December — about 12% of its daily operations, according to [the Times of India](https://timesofindia.indiatimes.com/city/mumbai/over-51000-indigo-passengers-affected-after-microsoft-azure-outage-airline-cancels-287-flights-31134-rebooked-and-3497-seek-refunds-mumbai-accounts-for-52-cancellations/articleshow/136719614.cms), citing a statement from India's Ministry of Civil Aviation. Of the 51,264 passengers affected, 31,134 were rebooked on alternate flights and 3,497 requested refunds. Mumbai's airport alone recorded 52 cancellations.

IndiGo's systems were restored around 06:00 local time and stabilised by 06:30, according to the ministry. The Guardian also reported that the DGCA had advised all airlines on 10 December to put alternative systems in place for IT-outage business continuity — advice that came just days before the outage.

Separately, the same weekend brought a fresh disruption. On 14 December, Microsoft confirmed an issue affecting the Azure Front Door networking routing layer in West Europe, incident ID MO1591835, according to [TechCrunch](https://techcrunch.com/2026/12/14/microsoft-is-investigating-a-new-outage-affecting-microsoft-365-services-including-teams/). That incident impacted Teams, SharePoint Online, OneDrive for Business, Office for the Web, the Microsoft 365 admin center, Microsoft Defender for Office 365, and Microsoft Graph. Microsoft said it was rerouting requests to alternative infrastructure for partial recovery; it has not said whether the two incidents are connected.

## A Pattern of Bad Changes

The outage is the latest in a string of Microsoft disruptions this autumn, all attributed to problematic code. In November, a global Microsoft 365 outage took down Teams, Outlook, Copilot and other services for roughly 36 hours; Microsoft said it was "deeply sorry" and blamed a code change that included bugs. The Register noted that an October code change broke the Exchange Admin Center, and that a September update disrupted hybrid cloud infrastructure.

For Microsoft, the engineering failure is also a reputational one. The Register's assessment of the cause was blunt: "We broke our own cloud while trying to upgrade it." The outlet also argued that hyperscalers promise better reliability and uptime than users can achieve themselves, but don't always live up to those promises.

## Why Storage Is So Dangerous to Break

The technical anatomy of the outage explains much of the breadth. Because storage sits at the foundation of the cloud architecture, a single point of failure ripples upward — into databases, application hosting, and messaging services — with almost no buffer in between. As The Paper framed the core problem: the fault originated inside Microsoft's own software change, not an external attack and not a force-majeure hardware failure; and a failure at storage's layer amplifies rapidly along the dependency chain.

That geometry puts a spotlight on the dependence of large companies on a single provider. Many firms run multi-cloud strategies, splitting workloads across providers to reduce the risk that one outage takes them offline. Others rely on one cloud for the simplicity of a single platform — a choice that turned out to be costly this week, with affected enterprise customers including Snowflake, MongoDB, Elastic and PowerSchool, according to GeekWire, as Interesting Engineering reported.

At the Ignite conference, Microsoft CEO Satya Nadella acknowledged, per The Paper, that Microsoft still has work to do on service resilience following November's outage, and promised to keep learning lessons and improving reliability.

## What to Watch

Microsoft has not yet published a definitive root-cause report. Its preliminary finding of memory corruption in the RDAgent Host Agent — linked to a software or configuration change — is still under investigation, and the company has not confirmed whether the consecutive Azure and Microsoft 365 incidents share a cause.

Watch for that root-cause analysis. It will matter beyond the incident report: how Microsoft reconciles rapid feature deployment with the resilience it promises customers is becoming a recurring question, and one that repeated code-driven outages are increasingly likely to sharpen.
