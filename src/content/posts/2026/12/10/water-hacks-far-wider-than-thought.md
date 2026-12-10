---
story_id: story_a374f6d4
title: Water Hacks Far Wider Than Thought, New Research Finds
date: '2026-12-10T18:22:00Z'
meta_description: New Dragos research reveals the July 2026 water-utility cyberattacks
  were a global campaign that quietly altered thousands of industrial devices.
slug: water-hacks-far-wider-than-thought
read_time_minutes: 6
word_count: 1064
tags:
- critical infrastructure
- cybersecurity
- industrial control systems
- water utilities
- TURNTAG
- United States
categories:
- Technology
- National Security
style: formal_news
draft: false
---
# Water Hacks Far Wider Than Thought, New Research Finds

A cyber campaign that forced U.S. water utilities onto manual operations over the summer was far broader and more sophisticated than authorities first understood, reaching thousands of industrial devices across more than two dozen countries, according to new research released by the industrial cybersecurity firm Dragos. The findings, [reported by NPR](https://www.npr.org/2026/12/09/nx-s1-6069939/cyberattack-water-facilities-research) on December 9, recast what initially looked like a lockout attack on American water systems as part of an automated, global effort that also silently altered the physical settings of machinery in the water, oil and gas, and manufacturing sectors.

At the center of the disclosure is a previously unreported piece of malware that Dragos calls TURNTAG, which the firm describes as the tenth known malware specifically built to attack industrial control systems (ICS) since the discovery of STUXNET more than a decade ago. Unlike earlier threats, TURNTAG required no software exploit and no stolen credentials to do its work. It simply needed the targeted devices to be reachable from the open internet.

"Disrupting industrial equipment at scale now depends on exposure, not skill," Riley Pearson, a senior manager of adversary hunting at Dragos, wrote in an email to NPR.

## Two Waves, One Campaign

The new account divides the July activity into two distinct waves against internet-exposed Rockwell Automation programmable logic controllers, the hardware that controls physical processes such as pumps, valves, and chemical dosing.

In the first wave, which unfolded July 26–27, attackers compromised MicroLogix 1100 and 1400 controllers at U.S. water and wastewater utilities, changing passwords and IP addresses to lock operators out of nearly 2,000 controllers at more than 100 utilities. Victims reported switching to manual operation, issuing boil-water advisories, and shutting down plants. A subsequent wave, running July 28–31, deployed TURNTAG against roughly 300 CompactLogix controllers and interfered with configuration values and critical states—with about 97 percent of targeted controllers showing at least one altered value, [according to Dragos](https://www.dragos.com/blog/turntag-ics-malware-struvite).

Dragos [attributes the campaign](https://www.dragos.com/threat/struvite) to a newly tracked threat group it calls STRUVITE, which it says selects controllers by internet exposure and location rather than by specific sites. "STRUVITE … finds industrial controllers reachable from the internet and acts on them directly, often through automation and at scale," the firm wrote. In doing so, an adversary "with little skill or process knowledge can disrupt operational technology at scale."

## The Danger of the Quiet Second Wave

The two waves differed in a way that matters greatly for defenders. In the first, operators knew something was wrong because they had been locked out. In the second, manipulated controllers kept running normally until the change surfaced in the physical process—making tampering far harder to detect.

Pearson said the hackers were "trying to disable alarms and push equipment toward its limits with little understanding of the processes behind them." Because an owner without a known-good record of controller settings has no easy way to confirm what was altered, the research raises the possibility of delayed or latent physical consequences that may not yet have surfaced.

Dragos cautioned that the real-world effect at any single site depends on how a controller is programmed, whether independent safety systems are in place, and how quickly operators respond. There is no evidence that the attacks caused dangerous impacts to drinking water; the outages instead brought disruption and uncertainty to affected communities.

## Attribution Remains Unsettled

Public discussion of the July attacks has pointed toward Iran, particularly given prior Iran-linked hacking of U.S. water infrastructure and the broader geopolitical climate. A former White House cyber official, Jake Braun, told NPR in August that the activity looked like "a shot across the bow from Iran." But Dragos said it has not corroborated a connection to CyberAv3ngers—an Iran-linked hacktivist persona that overlaps with a Dragos-tracked group called BAUXITE—and it tracks STRUVITE as a separate group, making no state attribution of its own. The U.S. government likewise has not formally accused any nation.

The firm did note that STRUVITE appears to use large language model assistance for reconnaissance and tool generation—assistance rather than autonomous AI attack, but a sign of how artificial intelligence is lowering the barrier to entry for less-skilled adversaries. The FBI's Internet Crime Complaint Center issued a related public service announcement in December 2026 warning about AI-enabled threats to critical systems.

## Why Water Is So Exposed

The vulnerabilities the campaign exploited are structural. The United States operates more than 150,000 water and wastewater systems, many relying on aging operational technology that cannot easily be patched, replaced, or secured. Fixes often require manufacturer certification and taking plants offline; sometimes no fix exists. "Water isn't data," Mike Searight, a former chief information officer for Waco, Texas, told NPR. "Breach a billing system and it costs money … breach a treatment plant people get sick, or untreated sewage ends up in a river."

The federal government has recently moved to address Iran-linked threats to industrial machines through a [CISA advisory](https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-097a) on actors targeting internet-facing controllers. Sector groups have also scrambled to respond, with the water-sector information-sharing body WaterISAC convening calls and the EPA holding an emergency webinar. The American Water Works Association has called on Congress to expand federal cybersecurity funding for the sector.

## What to Watch

Dragos is urging asset owners to start with visibility: taking inventory of which controllers they run, which are reachable from the internet, and which outside sources are communicating with them. Broader defenses fall into five areas—ICS incident response, defensible architecture, network monitoring, secure remote access, and risk-based vulnerability management. Volunteer efforts such as Braun's Project Franklin and a new Water Watch Center are working to help small and rural utilities, which Dragos said are most at risk when controllers sit behind cellular gateways at remote sites.

Several questions remain open. Neither the government nor Dragos has formally named a nation behind the attacks, and the true number of affected devices worldwide may still be larger than the roughly 2,300 controllers identified so far. Whether dormant tampering will later surface in physical processes—and whether Congress will fund a sector-wide security overhaul—are the developments to watch in the months ahead.

What the research makes clear is that the distance between a curious hacker and a disrupted water system has narrowed sharply. As Rob Lee, Dragos's chief executive, put it to NPR in August: "I can't recall a time when there's been this many targets at once with operational impact."
