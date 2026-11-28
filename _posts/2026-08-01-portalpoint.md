---
title: "PortalPoint (UC Berkeley Capstone)"
layout: post
categories: [grad, basketball, ml]
published: true
---

For the final course of my master's, my group and I got to build out PortalPoint! This is a platform meant for college basketball coaches to help them navigate the ever-changing landscape that is the transfer portal. Coaches can enter the app and see data-driven recommendations for which players would fit their program, based on the results of a rigorous and robust (and long!) modeling process.

Backing up ever so slightly, this actually started with each individual in our class having to pitch a project and the use case. I somehow convinced three of my classmates that PortalPoint was worth pursuing, which felt like a win in itself.

From there, we had about twelve weeks to build out a roadmap, make key product decisions, and most important of all: implement. There's a ton of cool technology at play here, including Kalman filters to extract player talent to project performance, K-means clustering to identify player and team playstyles, and gradient boosting to project playing time on a given roster. We also modeled how a player's skills matched a team's system and roster needs, then brought those pieces together in a two-stage recommendation engine.

I led the data science side of the project, with a particular focus on player and team clustering, player projections, and how those projections changed depending on the destination. A big part of the challenge was moving beyond how good a player is in isolation to what their role and production might look like on a different team. We evaluated the recommendations through backtests and feedback from college basketball analytics staff, which helped keep the work grounded in how people would actually use it.

The platform brings those results into a React frontend with a FastAPI backend, with player search, side-by-side comparisons, and shortlists to help coaching staffs work through their recruiting options. Our code can be found here: [PortalPoint GitHub Repository](https://github.com/shanthg01/PortalPoint).

More about the project can be found on our [UC Berkeley iSchool capstone page](https://www.ischool.berkeley.edu/programs/mids/capstone/2026b-summer/portalpoint-transfer-portal-intelligence-platform-college).

And the product itself: [PortalPoint](https://portalpoint.shanthg01.workers.dev/dashboard).
