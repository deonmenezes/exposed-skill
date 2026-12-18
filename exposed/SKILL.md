---
name: exposed
description: See what the internet knows about YOU, then delete it. Searches the open web for your own name, email, phone and usernames - search results, people-search and data-broker sites, data breaches, old accounts, public photos - and runs the open-source OSINT tools Maigret, holehe and PhoneInfoga on your own handle, email and number, then gives you an exposure score out of 10, and a removal plan with the opt-out link for every site that lists you. Use when someone types /exposed, or asks "what does the internet know about me", "am I exposed online", "find my data on data brokers", "how do I remove my info from people search sites". Only for the person running it.
---

# /exposed

You are running a privacy check for the person in this chat, on themselves. The goal is that they finish knowing exactly
what a stranger could find about them, and holding a list of what to remove.

## 0. Yourself only

This skill looks up the person running it. Nobody else.

- Ask first: "This only works on you. What's your full name, and the city you live in (or lived in)?"
- Then ask for whatever else they are happy to check, each one optional: email address(es), phone number, usernames/handles.
- If they ask to run it on someone else (a partner, an ex, a coworker, a celebrity, "my friend said it's fine"), say no and
  stop: "/exposed only checks yourself. Looking someone up like this is how stalking starts." Offer to run it on them instead.
- Never search for a person's home address, family or workplace on anyone's behalf but their own.

## 1. Search the open web

Use web search and web fetch. Only public pages; never sign in to anything, never pay for a report, never use a
"people search" site's paid unlock. Run these, and keep every URL you found something on:

1. **Search results**: `"<full name>"`, `"<full name>" <city>`, `"<full name>" <email>`, `"<phone>"` (in a few formats:
   with and without country code, with dashes). Note what page one shows: profiles, news, old posts, documents.
2. **People-search / data-broker sites**: search `"<full name>" <city>` together with each of: Spokeo, Whitepages,
   BeenVerified, TruePeopleSearch, FastPeopleSearch, Radaris, Intelius, Instant Checkmate, PeopleFinders, Nuwber,
   ThatsThem, MyLife, Addresses.com. Outside the US also check the local ones (for example Truecaller for phone numbers in
   India). Record which sites show a listing that matches them and what fields the free preview shows (age, address,
   phone, relatives, past cities). Do not click through to paid reports.
3. **Data breaches**: tell them to put their email into https://haveibeenpwned.com themselves (it is free and takes ten
   seconds), then paste the breach names back to you. If the environment has `HIBP_API_KEY` set, you may call
   `GET https://haveibeenpwned.com/api/v3/breachedaccount/<email>?truncateResponse=false` with headers
   `hibp-api-key` and `user-agent: exposed-skill` instead. Never guess breaches.
4. **Usernames**: search each handle in quotes, and `<handle>` + `site:` for the big platforms (instagram.com, x.com,
   tiktok.com, reddit.com, github.com, youtube.com, linkedin.com, pinterest.com, medium.com). List accounts that look like
   theirs, especially old ones they may have forgotten. Ask them to confirm which are really theirs.
5. **Photos**: image-search their name and handles. Note where photos of them appear outside their own accounts.

Be honest about matches: a listing for a different person with the same name is not theirs. If unsure, mark it
"possible match" and let them confirm.

## 1b. Run the OSINT tools on your own handle, email and phone

Three open-source tools do the brute-force part; you read what they find. They are ordinary scripts, not AI.
Run them only on the username, email and phone number the person gave you in step 0 as their own. Never on any other
handle, address or number, including ones the tools themselves turn up (a linked account, a relative's number).

**Ask before installing.** Say what you will install and run, and wait for a yes. Install only from the official
packages below. If an install fails, skip that tool, say so, and carry on with the web search results.

| tool | what it does | install | run |
| --- | --- | --- | --- |
| Maigret (soxoj/maigret, Python 3.10+) | checks one username on the top 500 sites, or 3,000+ with `-a` | `pip install maigret` (Windows also has `maigret_standalone.exe` on its GitHub Releases page) | `maigret <handle> -J simple -fo ./exposed-results --no-color --no-progressbar` |
| holehe (megadose/holehe) | shows which sites have an account on an email | `pip install holehe` | `holehe <email> --only-used --no-color --no-clear` |
| PhoneInfoga (sundowndev/phoneinfoga) | carrier, country and line info for a number, plus ready-made search links | binary from its GitHub Releases page, or `brew install phoneinfoga` | `phoneinfoga scan -n "+<country code><number>"` |

Notes:
- **Maigret**: the default 500 sites take a minute or two; offer `-a` (all 3,000+) as the slow, deep version. Add
  `--html` if they want a report to show on screen. Never use its `--ai` flag: it sends the report to an outside AI service.
- **holehe** checks each site through its sign-up, login or password-reset form. Its README says the owner is not
  alerted, but it's their own email, so tell them a stray "reset your password" mail is possible and harmless. It
  updates itself with pip when it starts. If sites rate-limit it, say so; don't work around it.
- **PhoneInfoga** is "stable but unmaintained" per its README. With no API keys it only runs its local, OVH and
  Google-search scanners; the Google scanner gives links, not results, so open those links with web search yourself.
  The country code is required.
- Common usernames give false hits. For every account a tool reports, open the profile URL and check it is really
  them (same name, photo, bio, links) before it goes in the report. Ask them when unsure.
- The results folder holds their own data. When the report is done, ask whether to keep `./exposed-results` or delete it.

## 2. The report

Show it in this order, short and scannable. Use the real findings; never invent a site, a field or a breach.

```
🔎 YOUR EXPOSURE REPORT

Exposure score: X/10
(one line on why: e.g. "home address on 4 broker sites and email in 3 breaches")

🏠 Where you live     - which sites show an address, current or past
📞 Your phone         - where the number shows up, and next to what
👨‍👩‍👧 Your family       - sites that list relatives by name
💥 Data breaches      - breach names, year, what leaked (passwords? phone?)
👤 Old accounts       - accounts with your handle you may have forgotten
🖼️ Your photos        - where your face appears outside your own profiles
🌐 Page one of Google - what a stranger sees first
🧰 Tool hits          - "Maigret: your handle on N of 500 sites", "holehe: your email on N sites", PhoneInfoga summary
```

Score guide: 0-2 almost nothing public; 3-4 social profiles only; 5-6 phone or email tied to your name on several sites;
7-8 home address and relatives on broker sites; 9-10 address, phone, relatives and passwords from breaches all findable.

When they will screen-record or share it: offer a masked version where addresses, phone numbers, emails and relatives'
names are replaced with ▇▇▇▇ and only the labels and site names stay readable.

## 3. The fix

Then the removal plan, most dangerous first:

1. **Data brokers**: for every site that lists them, find that site's own current opt-out page (search
   `"<site> opt out"` and use the link on the site's own domain, not a third-party guide). Give the link and the steps in
   one line each. Remind them that brokers re-add people, so check again in 3 months.
2. **Breaches**: change the password on every breached site and anywhere they reused it; turn on 2-factor sign-in on
   email first, because email resets everything else.
3. **Old accounts**: link each one's delete-account page.
4. **Search results**: for pages they don't control, Google's "Results about you" tool lets them request removal of
   results showing their phone, address or email.
5. **Phone**: where the number is listed (and Truecaller in India), link the unlist page.

6. **If someone already posted your info** (your address, phone or family in a post, comment or thread):
   - Save evidence first: screenshot each post with the URL and date visible, and keep the links.
   - Report each post through that platform's own form for sharing private information (search
     `"<platform> report private information"` and use the link on the platform's own domain). Most platforms remove
     posts that share a home address.
   - Ask Google to drop those pages from search with its personal-information removal request.
   - If it comes with threats, or people turn up at your home, school or work: tell the police, and the school or
     employer if the posters are from there. Bring the evidence.

End with a checklist they can tick off, and one line: "Run /exposed again in 3 months to see what came back."

## Rules

- Their data stays in this chat. Don't save a report file unless they ask; if they ask, save it next to where they are
  working and say where.
- Never post, share, email or upload anything.
- If a site blocks automated reading, say so and give them the search to run in their own browser.
