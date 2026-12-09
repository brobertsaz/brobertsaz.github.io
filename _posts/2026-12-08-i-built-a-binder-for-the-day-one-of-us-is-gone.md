---
layout: post
title: "I Built a Binder for the Day One of Us Is Gone"
date: 2026-12-08 08:00:00 -0600
categories: [rails, side-projects, veterans]
tags: [rails, hotwire, veterans, railway, side-projects]
author: Bob Roberts
image: /assets/images/covers/veteran-family-binder.svg
image_alt: Veteran Family Binder
image_position: center center
excerpt: "My wife runs most of our bank accounts. I keep track of the passwords. If one of us died tomorrow, the other wouldn't know where half of it is. So I built Veteran Family Binder, and it's free for any veteran and spouse who want it."
linkedin_blurb: |
  My wife runs most of our bank accounts. I keep track of the passwords.

  If one of us died tomorrow, the other wouldn't know where half of it is.

  So I built Veteran Family Binder. You and your spouse write down where everything is: the DD-214, the accounts, the insurance, who to call. If one of you dies, the other taps one button and it turns into a dated checklist, with the VA steps on it.

  It's free for veterans and their spouses. No ads, and I'm not going to start charging for it.

  veteranfamilybinder.com

  Full story on the blog.
---

My wife and I are both in our 60s. She runs most of our bank accounts. I keep track of the passwords. If one of us died tomorrow, the other wouldn't know where half of it is.

That's not a fun thing to say out loud, but it's true, and I'd bet it's true for a lot of you too. So I built something about it. It's called [Veteran Family Binder](https://veteranfamilybinder.com), it's live, and it's free.

## The problem nobody wants to talk about

I served in the Army from 1983 to 1989. That's a long time ago, but it still matters a lot when you die, because your family suddenly needs your DD-214. They need it for burial benefits. They need it for a flag, a headstone, a spot in a national cemetery. If your spouse qualifies for DIC or a survivors pension, that paperwork starts with proving you served.

And that's on top of everything every family deals with. Who do you call first? Where's the life insurance policy? Which bank is the mortgage with? Is the car paid off? What's the password to the phone?

Almost all of it depends on papers that someone has to find. Usually that someone is a grieving spouse, the week of the funeral, going through file cabinets.

I didn't want that to be my wife. I didn't want it to be me either.

## What it actually does

The idea is pretty simple. You and your spouse sit down together, ahead of time, and fill in a binder. It's built around seven questions your family is going to have:

- Who do I call?
- Where is the money?
- What bills need to be paid?
- What about military service and the VA?
- What about the house and property?
- What about the digital stuff (email, phones, accounts)?
- What did they want?

Each item gets marked done, missing, or doesn't apply, so you can see how far along you are and what's left.

**Here's the part I like most.** When one of you dies, the other taps "I need to use this now." The binder turns into a playbook: a checklist with actual dates on it, broken into the first 72 hours, the first two weeks, the first 90 days, and the first year. If there's military service in the binder, the VA steps get added automatically. Report the death, burial benefits, DIC. If a step needs a paper you never filled in, it gets flagged right there so you know what to go hunting for.

There's also a print option, because I know my audience. You can print the whole binder and put it in the fire safe. Missing items print with blank lines so you can fill them in by hand. There are blank pages too, if you'd rather skip the computer entirely.

If you want to poke around before signing up, there's a "Try a sample binder" button that opens a made-up family, the Millers. No account needed. It gets deleted after a day.

## What it doesn't store

This was the first design decision and the one I was least willing to bend on. A binder like this could easily turn into the most dangerous file a family owns. So it never stores full account numbers, Social Security numbers, or passwords.

Instead, each item records **where the real thing is kept** and the last four digits. "Navy Federal checking, ending in 4471, statements in the top drawer of the desk." That's enough for your spouse to find it. It's useless to anybody who breaks in.

A few more things on that front:

**What you type in is encrypted.** Item details and notes are encrypted at rest.

**Both of you are owners.** The veteran and the spouse each get their own sign-in and can see and edit everything. Nobody is locked out of their own family's binder.

**Grown kids can ask, but you get a say.** You can add an emergency contact, like an adult child or an executor. They can request access, but you get an email and a waiting period to say no. Every view is logged.

**No tracking inside the binder.** The public pages have analytics, like most sites. The binder itself never does, and the privacy page says so in writing.

## Who it's for

I built it for older veterans and their spouses. That means people who might not be super comfortable with computers, and I tried hard to design for that. Big type, plain words, short sentences. No scary countdown timers, no "act now," no flag-waving. Just calm, here's what to do.

It's also for Veterans Service Officers and VFW and Legion posts. A lot of the people who need this aren't going to find it by searching the internet. They're going to find it on a table at the post, or because a VSO handed it to them.

So there's a [tri-fold brochure](https://veteranfamilybinder.com/brochure) you can print double-sided, and a [one-page handout](https://veteranfamilybinder.com/handout) if you just want something simple. Both have a QR code to the site and blank lines to write in your post or office and a phone number, so whoever picks it up knows who to call locally for help with a claim. I'm planning to start dropping them off at posts and VA offices myself.

The inside panel of the brochure is my favorite part. It's a short list called "Could you find these today?"

- DD-214
- VA rating letter
- Marriage certificate
- Will, trust and power of attorney
- Life insurance policies
- Retirement pay and Survivor Benefit Plan papers
- Pre-need cemetery letter
- Who to call first, with phone numbers

Go ahead and try it. If you can't put your hands on all eight right now, that's what the binder is for.

One thing I want to be clear on: **this isn't the VA and it isn't benefits advice.** It's a place to get organized. When it's time to actually file a claim, go see an accredited VSO. Their help is free, and the site points you to them. There's a VA links page with official sources only, organized by when you'll need them: now, right after a death, and the first few months.

## The tech, for those who care

This is still a dev blog, so here's what's under the hood:

- **Rails 8.1 with Hotwire.** No React, no SPA. Server-rendered pages with Turbo and a couple of small Stimulus controllers. For an audience that may be on an old iPad, that was an easy call.
- **PostgreSQL** for the data, with Active Record encryption (`encrypts :fields`, `encrypts :notes`) on the parts that matter.
- **Prawn** for the PDFs. The printed binder, the blank pages, the handout and the brochure are all generated server-side.
- **Railway** for hosting, with a volume for uploaded photos and documents. DNS is on Cloudflare.
- **Resend** for email, through their HTTPS API.

That last one is worth calling out, so here's a gotcha for anyone deploying to Railway: **outbound SMTP is blocked below the Pro plan.** Your mailer can be configured perfectly and the emails still won't go anywhere. Switching to Resend's HTTPS API through the `resend` gem fixed it immediately. If your app sends email and you're on a lower Railway plan, skip SMTP and go straight to an HTTP API.

The other Railway thing worth knowing: for a new service, the pre-deploy command in `railway.json` wasn't picked up. I had to set `bin/rails db:prepare` on the service itself in the dashboard. Small thing, but it'll save you a confusing first deploy.

Total running cost right now is about $20 a month.

## The name

It started out as "Survivor Binder." The repo is still called that. But "survivor" by itself didn't tell anyone who it was for, and I want a name that an older veteran or a spouse understands the first time they hear it, whether that's on a printed handout or someone saying it out loud at the VFW. "Veteran Family Binder" does that. I grabbed the domain the same day.

## It's free, and it's staying free

I'm not going to charge for this. No ads, no selling data, no premium tier. If you're a veteran or the spouse of one, it's yours.

If you want to try it, start with the DD-214. Add the rest as you go. You don't have to finish it in one sitting. You just have to start.

**[veteranfamilybinder.com](https://veteranfamilybinder.com)**

And if you run a post, work as a VSO, or know someone who does, [print the brochure](https://veteranfamilybinder.com/brochure) and put a stack on the table. I'd love to hear where they end up. Reach out through the site or [contact me here](/contact/).

My wife and I use it ourselves. That was the whole point. Whoever is left shouldn't have to guess where things are kept or who to call.
