---
layout: post
title: "I Wanted to Go to a Ranch. I Couldn't Find a Good List. So I Made One."
date: 2026-12-08 19:00:00 -0600
categories: [side-projects, cloudflare, travel]
tags: [side-projects, cloudflare-workers, vinext, ranch-vacations, seo]
author: Bob Roberts
image: /assets/images/posts/brand-book/on-the-horse.webp
image_alt: Me in a straw cowboy hat on a dun horse at Rowse's 1+1 Ranch
image_position: center 30%
excerpt: "Every ranch vacation list I found was thin, out of date, or flat wrong. So I built Brand Book, a free guide to 111 ranches where every fact is checked against the ranch's own website."
linkedin_blurb: |
  I wanted to go to a ranch. I couldn't find a good list of them. So I made one.

  Every list I found was thin, out of date, or wrong. The same ranch listed twice. Day trail rides listed as places to stay. Two sites giving two different answers to the same question.

  Brand Book is a free guide to 111 ranch vacations across 16 states. Every fact comes from the ranch's own website, with a date on it. If a ranch doesn't say something, the listing says so instead of guessing.

  And it sorts ranches by how much real ranch work you'll do, from just watching to actually working cattle.

  No ads. No ranch pays to be listed.

  ranchbrandbook.com

  Full story on the blog.
---

I wanted to go to a ranch. I couldn't find a good list of them. So I made one.

That's pretty much the whole origin story of [Brand Book](https://ranchbrandbook.com). But like most side projects, it got a little bigger than I planned.

## The hunt

When I started looking for a ranch vacation, every list I found was thin, out of date, or flat wrong. The same ranch showed up twice under two names. Places that only do day trail rides were listed as places to stay. Two different sites would give two different answers to the same simple question, like whether a ranch takes kids or what months it's open.

The bigger problem was that none of them answered the thing I actually cared about: **how much real ranch work do you get to do?** "Dude ranch" covers everything from a working cattle operation where you help move the herd, to a luxury resort with a spa and a horse barn out back. Those are very different weeks. Most lists just lump them together.

## The week that started it

In June 2026 I spent a week at [Rowse's 1+1 Ranch](https://ranchbrandbook.com/ranches/rowses-1-1-ranch) in the Nebraska Sandhills.

![Riding out to check cattle](/assets/images/posts/brand-book/riding-out.webp)

Every day we rode out to the pastures to check on the cattle. You're looking for things like pinkeye and foot problems, and if one looked like it needed doctoring, Jerry wrote down its ear tag number so we could find it again. We spent a long time one afternoon hunting for a single calf. Looking in bushes, under trees, down in the tall grass. It's hard to see every single one of the herd, but that's the job.

One day they were raking and rolling hay, and I rode along in the tractor. I always wondered where those big rolls of hay came from. Now I know.

![Riding along in the tractor for haying](/assets/images/posts/brand-book/hay-from-the-tractor.webp)

Three big meals a day, most of it grown or raised right there on the ranch. I gained like 5 pounds. I took a break from riding on the last day because my body was done, lol. And I came home already planning to go back.

I wanted other people to find a place like that without the hunt I went through. So I built Brand Book.

## What it is

Brand Book is a free guide to ranch vacations. Right now it lists **111 ranches across 16 states**, mostly in Wyoming, Montana, Colorado and Arizona, but stretching all the way out to Georgia and Virginia.

The main thing that makes it different: **it sorts ranches by how hands-on the stay is.** There's a slider on the homepage that goes from "Any ranch" to "Watch the work" to "Pitch in" to "Work cattle." Slide it all the way over and you're looking at real working ranches where guests help with the cattle. Leave it at the other end and you'll see family ranches and luxury places too. You can also filter by state, by month, by type (working, family, luxury, adults-only), and whether they take short stays. There's a map view if you'd rather browse that way.

Every ranch gets its own page with a locator map, the basics of what a stay looks like, what costs extra, and a link straight to the ranch to book. And for a lot of them, the ranch's actual registered cattle brand, pulled from the state brand books. That's where the name comes from. The tagline is "Ride for the brand. No branding required."

![The 1+1 brand burned into a table at Rowse's](/assets/images/posts/brand-book/brand-table.webp)

There's also a [Field Notes](https://ranchbrandbook.com/field-notes) section with longer guides. A printable packing list, when to go, what a ranch rate usually includes, rider weight limits ranch by ranch, which ranches are near which Yellowstone gate. And a few history pieces, like the history of the dude ranch and the Texas cattle drives, because I got a little carried away with the research.

## The rules

This is the part I care most about. A directory is only useful if you can trust it, so I set some rules for myself early and stuck with them.

**Every fact comes from the ranch's own website.** Not other directories, not review sites. Directories are where I find leads, never proof. Every listing links back to its sources and shows the date it was last checked.

**If the ranch doesn't say, the listing doesn't guess.** It just says "the ranch does not say." An honest blank is better than a made-up answer that looks complete.

**No prices.** Rates change every season and every ranch packages things differently, so comparing numbers across ranches is mostly misleading. Listings say what costs extra and leave the actual amount to the ranch.

**A ranch has to actually be a ranch.** To get listed, guests have to sleep on the ranch, ride the ranch's own horses with its own wranglers, and buy a real stay, not a room and an hourly trail ride. A golf resort with a stable out back doesn't count. A B&B with rides by the hour doesn't count either.

**No ads, and no ranch pays to be listed.** Most of the ranches on the site have never talked to me. I reach out to every one of them to ask if they want to send photos or change anything. If a ranch asks to come off the site, it comes off, and it stays off.

## The tech, for those who care

This one's a little more off the beaten path than my usual Rails stuff.

- **[vinext](https://github.com/cloudflare/vinext)**, which is the Next.js App Router API running on Vite, deployed to **Cloudflare Workers**.
- **D1 and Drizzle** for the database, though that's a story in itself (see below).
- **Cloudflare Workers Builds** deploys every merge to `master`.
- The homepage map is a hand-rolled SVG using an Albers projection, not a map library. It's zoomable and lazy-loaded, so phones don't pay for it until they need it.

A few things I learned along the way:

**Your auto-deploy might not be deploying.** I had Workers Builds hooked up and figured every merge was going out. It wasn't. Three PRs in a row failed at `npm ci` because the build image runs npm 10 and my lockfile was written by npm 11. Nothing told me. I only caught it when a change I "shipped" wasn't on the live site. The fix was regenerating the lockfile with `npx npm@10.9.2 install --package-lock-only`. Now I check the build status on the merge commit every time.

**Sometimes the best query is no query.** The listings started out in D1, and every cold start was reading thousands of rows, most of them from one image join with no index. But the listings only change when I deploy new seed data anyway. So I moved the whole catalog into the Worker bundle. Now a page load hits the database exactly zero times. The tables are still there for whenever something actually needs them.

**`next/link` broke client navigation in production builds under vinext.** Plain `<a>` tags work fine. Sometimes the boring answer is the right one.

## What's next

In June 2027 I'm headed to [Kara Creek Ranch](https://ranchbrandbook.com/ranches/kara-creek-ranch) in Wyoming. When I stay somewhere, I write it up on that ranch's page with my own photos, kept separate from the researched details. Rowse's has one now. Kara Creek will be next.

And I'm going back to Rowse's. Went to play cowboy and ride horses, and made friends for life.

If you've ever thought about a ranch vacation, go take a look: **[ranchbrandbook.com](https://ranchbrandbook.com)**. And if you know a ranch I'm missing, or you run one and something on your listing is wrong, there's a contact form on the site, and every ranch page links to it. I'll take care of it.
