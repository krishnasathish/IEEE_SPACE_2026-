### Working notes for my IEEE SPACE 2026 poster, space debris and sustainable orbits

## The pitch

Low Earth orbit is turning into the most congested highway humans have ever built, and nobody has invented the tow truck yet. Every satellite service we take for granted, weather, navigation, broadband, disaster response, depends on orbits staying usable. This poster looks at who's trying to clean up, how, and whether the technology and the rules can move faster than the junk accumulates.

That's roughly what I want the top banner to say. Title candidates so far: "Cleaning the Final Frontier" is the safe pick. "Orbit Overload" is punchier. A friend suggested "Space Junk: A Love Story" which is funny.

---

## How bad is it, actually?

Worse than most people think, and getting worse faster than it used to.

Surveillance networks currently track somewhere north of 40,000 objects bigger than about 10 cm. Only around 11,000 of those are working satellites. The rest is dead hardware, spent rocket stages, and shrapnel from past collisions and explosions. Below the tracking threshold it gets scarier: ESA's models put the population of 1–10 cm fragments at roughly 1.2 million, with something like 140 million pieces smaller than a centimeter. None of those small ones can be tracked individually. All of them are moving at 7 to 8 kilometers per second, which means a 1 cm fleck carries about as much kinetic energy as a hand grenade. Total mass up there: over 15,000 tonnes of human-made stuff.

Two numbers from ESA's 2026 environment report stopped me cold. Collision risk in LEO is up 20 percent in just two years. And at the 550 km altitude band, Starlink territory, the density of debris and the density of active satellites are now the same order of magnitude. The old mental model of "satellites flying through a debris field" doesn't work anymore. At that altitude, the traffic *is* the hazard.

For the timeline graphic I'm planning, four milestones tell the whole story. Sputnik in 1957 starts the clock. China's Fengyun-1C anti-satellite test in 2007 remains the single most damaging event ever, 3,400+ trackable fragments from one deliberate act, thousands still up there. Then 2009, when a dead Russian Cosmos satellite slammed into a working Iridium bird, the first accidental collision between two intact satellites. And finally the mega-constellation era from about 2019 onward, during which the tracked catalog grew by roughly two-thirds.

Worth a sidebar: the Kessler syndrome. Donald Kessler at NASA sketched this out back in 1978, a tipping point where collisions create debris faster than atmospheric drag can remove it, and the cascade becomes self-sustaining. It sounded theoretical for decades. Current modeling suggests some LEO shells may already be past that threshold. One study concluded that even if every launch stopped tomorrow, the debris population would keep growing for two centuries. Let that one sit for a second.

---

## Who's cleaning up, and how

This is the fun panel. The capture methods read like a heist movie's gadget list.

The robotic arm approach is the most mature. ESA contracted ClearSpace-1 as the first dedicated removal mission, going after a leftover Vega rocket adapter. Astroscale took a different route with magnetic capture, their ELSA-d demo grabbed a target using a magnetic docking plate, and their follow-up ADRAS-J flew right up to a real derelict rocket stage and inspected it at close range, which had never been done before with an uncooperative object. The British RemoveDEBRIS mission tested the scrappier options: it fired a net at one target and a harpoon at another. Both worked.

Then there are the passive tricks. Drag sails and tethers don't grab anything; they just make a dying satellite fall out of the sky faster. Cheap, simple, increasingly common. At the exotic end, several groups are studying ground-based lasers that nudge debris with photon pressure, still lab-stage, and politically touchy, because a laser that can move someone's dead satellite raises obvious questions about their live ones.

The quieter revolution is in tracking and traffic management. Commercial radar networks like LeoLabs now see objects down to a couple of centimeters, something only militaries could do a decade ago. And this is where machine learning has genuinely earned its place: operators get thousands of conjunction warnings a day, far too many for humans to triage, so ML models now rank the alerts, predict what tumbling objects will do, and in Starlink's case handle collision avoidance autonomously with no human in the loop. That's my bridge to the AI/ML special session.

One more thread that belongs here: prevention through design. New satellites increasingly carry grappling fixtures so a future servicer can catch them, use materials chosen to burn up completely on reentry, and vent leftover fuel and drain batteries at end of life, stored energy being the number one cause of satellites spontaneously exploding, which still happens more than you'd expect.

---

## The business side

The industry context matters because it explains both the urgency and the money.

Starlink alone has launched over 12,000 satellites with approval for up to 42,000. Amazon's Kuiper and China's Qianfan are stacking thousands more on top. Launch traffic sets a new record basically every year now. Meanwhile a genuine commercial ecosystem is forming around the problem: tracking-as-a-service companies, the first paid removal contracts going to Astroscale and ClearSpace, national programs like Japan's CRD2.

The economics are the sobering part. The World Economic Forum pegs debris-related costs, dead satellites, degraded services, fuel burned dodging junk, in the tens of billions already. They call it a hidden tax on space operations, which is a good phrase and I might steal it for the poster. On the flip side, servicing and removal share the same core technology (rendezvous, robotics, capture), so every dollar spent on cleanup also matures the in-orbit servicing and manufacturing market. That dual-use-in-a-good-way angle is underappreciated.

I want a line about ISRO too: their Debris Free Space Missions initiative commits all Indian space actors to debris-free operations by 2030, and the NETRA program gives India its own surveillance capability. Local relevance never hurts a poster.

---

## Why anyone outside this field should care

Short version: everything runs through orbit now. Broadband constellations and the coming 6G non-terrestrial networks. Earth observation for climate and agriculture and disaster response. GPS, Galileo, NavIC. Military early warning. Human spaceflight, the ISS dodges debris several times a year, and India's planned space station (which gets its own special session at this conference) will inherit a nastier environment than the ISS ever faced.

The framing I keep coming back to: a single collision at 550 km doesn't destroy one satellite. It degrades an entire orbital shell that weather forecasting, emergency communications, and disaster relief all share. Debris is infrastructure risk, not just an astronomy problem.

---

## The hard parts, and where the openings are

Honest accounting of the obstacles first, because a poster that pretends this is solved would be embarrassing.

Money is the big one. A removal mission runs somewhere between $100 million and $500 million, and stabilizing sun-synchronous orbit alone probably requires pulling down five to ten large objects every single year. Nobody has figured out who pays. There's no polluter-pays regime, no orbital-use fee, nothing.

The law is arguably worse than the economics. Under the Outer Space Treaty, the launching state keeps jurisdiction over its objects forever, meaning you legally cannot touch another country's dead satellite without permission, even if it's an obvious hazard drifting toward your constellation. And every capture technology is inherently dual-use: a spacecraft that can grab a derelict can grab something that isn't a derelict, which makes defense establishments nervous about everyone else's cleanup robots.

Add the tracking gap (those 1.2 million lethal-but-invisible fragments), the sheer difficulty of catching a tumbling uncooperative object, and the reluctance of operators, especially military ones, to share precise orbital data, and you have a genuinely hard multidisciplinary problem.

Which is exactly why it's a great field to be entering. The opportunities mirror the challenges almost one to one. Servicing and removal are becoming an industry. Autonomous rendezvous and conjunction triage are wide-open ML problems. Someone will eventually build the compliance-and-insurance business around debris rules. And there's a long-shot but fascinating circular-economy idea: fifteen thousand tonnes of aerospace-grade aluminum already in orbit, at a time when launching mass costs thousands of dollars a kilo. Today's junk could be tomorrow's feedstock for in-orbit manufacturing.

---

## Rules of the road

The governance story fits nicely on a timeline, tightening decade by decade.

The IADC guidelines came first, twelve major space agencies agreeing on technical basics like post-mission disposal and passivation. The UN's COPUOS adopted its mitigation guidelines in 2007 and the broader Long-Term Sustainability guidelines in 2019. ISO 24113 turned all of it into an actual engineering standard that flows into mission requirements. The old norm said deorbit within 25 years of end-of-mission; the US FCC cut that to five years for new LEO licenses in 2022, and the industry mostly groaned and complied. ESA went further with its Zero Debris approach and the 2023 Zero Debris Charter, aiming for debris-free European missions by 2030, and notably extending the ambition to lunar orbit before cislunar space gets crowded. ISRO's 2030 commitment parallels it.

For an IEEE audience it's worth noting where IEEE itself plugs in: the AESS community works on SSA data standards, sensor interoperability, and assurance for autonomous systems. Whoever writes the standards shapes the market, a decent closing thought for that panel.

---

## Where this is all heading

My crystal ball for the last panel: fleets of autonomous servicers doing inspection and capture without ground control in the loop. Space traffic management that actually resembles air traffic control, with automated right-of-way rules instead of today's polite emails between operators. Debris recycling moving from paper studies to demos. And design-for-servicing becoming a default requirement, every satellite launched with a docking plate and a funded disposal plan, sustainability baked in rather than bolted on.

The closing line I'm leaning toward: orbit is a finite natural resource. The question stopped being whether we clean it up. It's whether the technology, the standards, and the money arrive before the cascade does.

