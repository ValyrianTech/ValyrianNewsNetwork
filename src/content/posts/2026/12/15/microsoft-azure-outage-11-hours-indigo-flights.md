---
story_id: story_c9e85f4d
title: Azure Outage Lasts 11 Hours, Grounds IndiGo Flights
date: '2026-12-15T05:30:00Z'
meta_description: A multi-region Azure Storage outage that lasted 11 hours traced
  to a suspected software change, forcing IndiGo to cancel nearly 300 flights.
slug: microsoft-azure-outage-11-hours-indigo-flights
read_time_minutes: 5
word_count: 840
tags:
- Microsoft Azure
- cloud outage
- IndiGo
- Azure Storage
- India aviation
- International
categories:
- Technology
- Business
style: formal_news
draft: false
---
# Microsoft Azure Outage Lasts 11 Hours, Grounds IndiGo Flights

Microsoft's Azure cloud platform suffered a multi-region storage outage that ran for more than 11 hours and cascaded into dozens of dependent services, an incident the company has linked to a suspected software or configuration change rather than an attack. The disruption, which began on Sunday, December 13, forced India's largest airline, IndiGo, to cancel nearly 300 flights and affected more than 51,000 passengers.

According to Microsoft's [status history](https://azure.status.microsoft/en-us/status/history/), customer impact ran from about 17:20 UTC on December 13 to 04:30 UTC on December 14. The company said affected customers "experienced failed storage operations, increased latency, and intermittent availability," and that other Azure services depending on the impacted storage—including virtual machines and database services—also experienced disruption.

## Root Cause: A Host Agent in Distress

The failure originated in Azure Storage infrastructure, which Microsoft said affected "a subset" of its storage estate across multiple regions. The culprit, per the company, was RDAgent, the Host Agent software that manages the servers supporting Azure Storage.

As [The Register](https://www.theregister.com/off-prem/2026/12/13/microsofts-latest-outage-is-mostly-over/5316267) reported, Microsoft said the component was "unexpectedly terminating or failing to start, causing affected servers to enter an unhealthy state and become unavailable to serve storage requests." The company identified "indications of memory corruption within the Host Agent" and suspects a recent software or configuration change introduced the bug.

Microsoft moved to contain the spread by pausing deployments across its standard deployment systems at 19:20 UTC, after which the rate of new server failures stabilized. A Microsoft spokesperson told [CNBC](https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html) that "this is not a cyberattack and customer data is not at risk of being lost."

## Recovery Delayed by Tooling and Permissions

Engineers validated a manual recovery procedure that clears the agent's internal state, restarts the component and resets the server's health status—without requiring a reboot. But rolling it out everywhere proved slower than hoped.

According to [Ars Technica](https://arstechnica.com/gadgets/2026/12/microsoft-cloud-reliability-woes-continue-with-11-hour-azure-outage/), Microsoft's report noted that "initial challenges with recovery tooling and permissions delayed broader automation, while we continued restoring affected infrastructure manually." Roughly three hours and 35 minutes elapsed between validating the recovery procedure and the automated rollout, the outlet reported. By 04:26 UTC on December 14, Microsoft said more than 99.99% of affected virtual machines had recovered, and the status page cleared the incident minutes later.

## The Failover Warning That Worried Enterprises

For organizations with disaster-recovery plans, the outage delivered an unwelcome message. Microsoft warned that several Azure paired regions were also experiencing storage failures, meaning geo-failover might not restore availability. It further cautioned that unplanned failover "can result in data loss because replication between regions is asynchronous."

[UptimeRobot](https://uptimerobot.com/knowledge-hub/reports-research/azure-outage-december-2026/) noted that the warning meant customers had two checks to run before failing over—whether the paired region was healthy, and when it last synchronized. The outage also propagated to third-party vendors running on Azure, with Elastic, MongoDB, Datadog and Palo Alto Networks all reporting related incidents.

## India's Aviation Capital Takes the Hit

Nowhere was the real-world impact sharper than in India. IndiGo, which holds more than 65% of the domestic market and operates over 2,200 flights a day, saw its reservation and check-in systems disrupted around midnight local time. As [The Indian Express](https://indianexpress.com/article/india/indigo-flights-cancelled-delayed-global-microsoft-azure-outage-refund-rescheduling-11004561/) reported, 298 IndiGo flights were cancelled as of 3:30 pm on Monday—over 13% of its schedule. India's Ministry of Civil Aviation estimated 51,264 passengers were affected, with 31,134 rebooked and 3,497 opting for refunds. Delhi was the worst-hit hub with 92 flights cancelled.

Civil Aviation Minister K Rammohan Naidu said the ministry may convene airlines and airport operators to assess dependence on foreign servers and explore "indigenous" technology solutions. The disruption came just days after the Directorate General of Civil Aviation issued a December 10 advisory circular requiring airlines to strengthen contingency plans for IT outages, report significant disruptions within two hours, and file root-cause reports within seven days.

## Analysis: A Pattern of Self-Inflicted Outages

The Azure incident lands roughly a month after a major Microsoft 365 outage on November 12 that disrupted systems worldwide and prompted internal "Code Red" memos calling for an overhaul of incident response—including a one-hour recovery goal for major incidents. That target applied to the Microsoft 365 organization, a separate division from Azure Storage.

As The Register put it: "We broke our own cloud while trying to upgrade it." The outlet noted that hyperscale operators "claim they're masters of resilience" but "don't always live up to those promises." The broader pattern—bad code changes at Microsoft, AWS and Google alike—raises uncomfortable questions about whether consolidation onto a handful of cloud providers concentrates risk faster than those providers can contain it.

## What to Watch

Microsoft said a preliminary Post-Incident Review should be available within 72 hours of mitigation, which could illuminate exactly what change triggered the memory corruption. Still unresolved: the definitive root cause, the full scope of affected customers and regions, and any financial impact assessment. For enterprises, the paired-region failure is likely to prompt a hard look at geo-redundancy assumptions. For India, the question is whether a single cloud provider's bad night can be allowed to ground a national airline again.
