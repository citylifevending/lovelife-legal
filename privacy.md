---
title: LoveLife Privacy Policy
---
# LoveLife Privacy Policy

**Last updated: 17 August 2026**
**Effective: on first public release of LoveLife 1.0**

---

## Who we are

LoveLife is a dating app operated by **AGENTIQFLOW LLC** ("LoveLife", "we", "us").
AGENTIQFLOW LLC is the **data controller** for the personal information described
in this policy.

**Contact for privacy questions, data requests, and complaints:**
rickx888@gmail.com

LoveLife is for people **aged 18 and over only**. We do not knowingly collect
information from anyone under 18. See "Children" below.

---

## The short version

- We collect what a dating app needs to work: how to sign you in, who you are,
  what you look like, roughly where you are, and who you have interacted with.
- We use your **precise location** to show you people within your chosen distance.
  We do not sell it. We do not sell anything.
- Your **photos are scanned automatically** for adult and unsafe content before
  anyone else can see them. That scan sends the image to Amazon Web Services.
- We show **no ads**, run **no analytics or tracking software**, and share nothing
  with advertisers or data brokers.
- You can **delete your account and your data from inside the app**, at any time,
  without asking us.

---

## 1. Information you give us

### Account and sign-in
Depending on how you sign in, we receive and store:

| Sign-in method | What we receive |
|---|---|
| Phone number | Your phone number in international format. A one-time 6-digit code is sent to it by SMS. |
| Sign in with Apple | The identifier Apple issues for you, and the name and email address you choose to share (Apple lets you hide your real address behind a relay address; if you do, we only ever see the relay). |
| Google | Your Google account identifier and the email address on that account. |

We never receive or store your Apple or Google password. We do not store SMS
codes after they are used.

### Your profile
You choose what to put here. We store:

- Display name
- **Date of birth** — used to calculate and show your age, and to enforce the 18+
  requirement. Your full date of birth is never shown to other users; only your
  age in years is.
- Gender, and the genders you want to be shown
- A short bio (up to 500 characters)
- Answers to profile prompts
- Optional self-described attributes: religion, political outlook, whether you
  want children, ethnicity, the kind of relationship you are looking for, height,
  education, languages you speak, star sign, pets, how you exercise, and whether
  you smoke, drink, or use cannabis. Every one of these is optional and can be
  left blank, and each one you fill in is shown on your profile and can be used
  by other people as a matching filter.
- 2 to 6 photos

Some of these — religion, political outlook and ethnicity in particular, together
with your smoking, drinking and cannabis answers, and the fact that you are using
a dating app at all — are treated as **special category / sensitive personal
data** under GDPR and comparable laws. You provide them voluntarily and
we process them **on the basis of your explicit consent**, given when you choose
to fill them in. You can remove any of them at any time by editing your profile,
and you can withdraw consent entirely by deleting your account.

### Voice intro (optional)

You may record one short voice intro, up to about 20 seconds, which is stored as
an audio file and played by people who view your profile. It is entirely
optional; you can delete it at any time from Edit Profile, and deleting your
account deletes it with everything else.

**We do not listen to it, and we do not screen what you say.** Voice intros are
checked automatically only for file size and format — there is no transcription
and no automated review of the content. This is different from photos, which are
screened for unsafe content before anyone sees them. Voice intros are moderated
**reactively**: if someone reports a recording and we agree it breaks our rules,
we remove it everywhere at once and may ban the account. If you would rather not
publish audio, simply do not record one.

### Your preferences
Minimum and maximum age, maximum distance, which genders you want to see, and any
optional attribute filters you set.

### Verification selfie (optional)
If you choose to verify your profile, we ask for a selfie. It is compared
automatically against your existing profile photos to check that they are the
same person (see "Automated photo checks" below).

**Your verification selfie is never shown to other users.** It is stored in a
private area of your own folder and no other account can access it.

### What you send to other people
- Text messages you send in chats with your matches, including when they were
  sent and when they were read.
- Reports you file about other users, including the reason and any detail you
  write.
- Who you have liked, passed, superliked, matched with, unmatched, and blocked.

---

## 2. Information we collect automatically

### Precise location
With your permission, we collect your device's **precise location (latitude and
longitude)** and store it as a single point on your profile, along with the time
it was last updated.

- **Why:** the entire app depends on it. We use it to work out how far away other
  people are, to filter the deck to your chosen distance, and to show a distance
  on each card.
- **What others see:** only an approximate **distance** from you (for example
  "8 miles away"). Other users never see your coordinates, your address, or a map.
- **Control:** location permission is requested in the app and can be revoked at
  any time in your device settings. Without a location we cannot build a deck, so
  the core of the app will not work.
- We collect location when you set it up and when you refresh it. We do **not**
  track your location in the background.

### Push notification token
If you allow notifications, we store a push token issued by Expo's push service
for your device, so we can tell you about new matches and messages. It is kept in
a separate, private table that no other user can read. Turn notifications off in
your device settings and we stop sending them.

### Usage records needed to run the service
- Your daily like count (we cap free likes per day and have to count them
  server-side).
- When you were last active (used to order the deck and to hide long-dormant
  profiles).
- Boost periods you have started.
- Your subscription status and expiry.
- Whether you want the email digest (on by default; switch it off any time in
  Settings → Notifications). If you leave it on, we may email you at your account
  address about likes and matches you missed while you were away. The email
  contains only your first name and counts — never message contents — and carries
  no tracking pixel and no click tracking. Every digest tells you how to stop
  them, and you can email rickx888@gmail.com to be switched off immediately.

### What we do **not** collect
We want to be specific, because most dating apps cannot say this:

- **No analytics.** There is no analytics or product-measurement software in the
  app.
- **No crash-reporting or session-recording software.**
- **No advertising, no ad networks, no ad identifiers (IDFA / GAID).**
- **No tracking across other companies' apps or websites**, by us or by anyone on
  our behalf.
- **No contact list, no calendar, no health data, no browsing history.**
- We use your microphone **only** while you are recording a voice intro, and only
  if you record one. We never listen in the background and never record without
  you holding the button.
- We do not buy personal information about you from data brokers.

---

## 3. Automated photo checks

This matters, so it gets its own section.

**Every profile photo you upload is scanned automatically before it can be shown
to anyone.** The image is sent to **Amazon Rekognition**, a service operated by
Amazon Web Services, which returns labels indicating adult, suggestive, violent
or otherwise unsafe content.

- A photo whose labels fall into a category we refuse is **rejected** and is
  never shown to other users. You can still see it in your own photo grid, marked
  as rejected, and delete it.
- A photo that comes back clean is **approved** and becomes visible.
- Until a photo has been checked it stays pending and is shown to nobody.

Automated screening rejects explicit nudity, violent or visually disturbing
imagery, and hate symbols; images it cannot categorise confidently are held as
pending for a person to look at, and ordinary swimwear or a drink in the picture
are not on their own grounds for rejection.

**If you submit a verification selfie**, the selfie and up to three of your
approved profile photos are sent to **Amazon Rekognition's face comparison
service** to measure whether they show the same person. We store the resulting
decision (approved or rejected) and a similarity score. We do not build or keep a
face template or biometric identifier for identification purposes, we do not use
it to recognise you anywhere else, and we do not share it with anyone.

**Human review.** Automated screening is not the only check. Reports filed by
users, and accounts flagged by them, are reviewed by a person on our team through
an internal moderation console. A reviewer can see reported profiles, their
photos, their voice intro, their account status, and the email address or phone
number the account signed up with, in order to act on a report, and can ban an
account. Every moderation action a reviewer takes is written to an internal audit
log.

**Your rights around automated decisions.** Photo approval and verification
decisions are made automatically. If a photo or a verification is rejected and
you believe that is wrong, email rickx888@gmail.com and a person will look at it.
You have the right to that human review, to express your point of view, and to
contest the decision.

---

## 4. How your information is used

We use your information to:

- Create and secure your account, and sign you in
- Build your deck: find people within your distance and age range whose
  preferences and yours are compatible, and who you have not already swiped on
- Show your profile to those people
- Create matches and deliver your messages in real time
- Send push notifications about matches and messages
- Screen photos and run profile verification (section 3)
- Enforce daily like limits, boosts, and subscription entitlements
- Investigate reports, block abusive accounts, and ban users who break our rules
- Meet legal obligations and respond to lawful requests

**Legal bases (GDPR).** Where GDPR applies, we rely on:

| Purpose | Legal basis |
|---|---|
| Running the app and providing matches, chat and profile features | Performance of a contract (our Terms) |
| Optional sensitive profile fields (religion, political outlook, ethnicity, and the smoking/drinking/cannabis answers), and dating-app use generally | Your explicit consent |
| Location processing | Your consent (device permission), and performance of the contract |
| Photo moderation, verification, safety, anti-abuse, banning | Legitimate interests in keeping users safe, and our legal obligations for user-generated content |
| Push notifications | Your consent (device permission) |
| Billing and subscription management | Performance of a contract |

---

## 5. Who your information is shared with

### Other users
Other users of LoveLife can see: your display name, your age, your approximate
distance from them, your photos that passed moderation, your bio and prompt
answers, any optional attributes you filled in, and whether you carry a
verification badge. People you match with can additionally see your messages.

They cannot see: your phone number, your email address, your exact date of birth,
your coordinates, your push token, your verification selfie, your subscription
status, or anything you have reported.

### Service providers
We use a small number of companies to run the service. They process data on our
instructions and are not permitted to use it for their own purposes.

| Provider | What they handle | Where |
|---|---|---|
| **Supabase** | Hosting, database, authentication, photo storage, realtime chat | United States |
| **Amazon Web Services (Rekognition)** | Automated photo screening and verification face comparison | United States |
| **Expo (Expo Application Services)** | Delivery of push notifications | United States |
| **Resend** | Sending the optional email digest about activity you missed | United States |
| **Twilio** | Sending your SMS sign-in code | United States |
| **Apple, Google** | Sign-in, app distribution, and in-app purchase processing | United States |
| **RevenueCat** | Recording which subscription you hold and when it expires | United States |

Apple and Google process your payment. **We never see or store your card
details.**

### Legal and safety
We may disclose information where we are legally required to, or where we
reasonably believe it is necessary to investigate fraud or abuse, to enforce our
Terms, or to protect someone from serious harm.

### Business transfers
If AGENTIQFLOW LLC is acquired or merged, your information may transfer as part
of that transaction. You would be told before it happened, and any new owner
would be bound by this policy or you would be given the chance to delete your
account first.

### What we never do
**We do not sell your personal information, and we never have.** We do not share
it for cross-context behavioural advertising. We do not sell or share location
data with anyone. Under the CCPA/CPRA definitions of "sell" and "share", we do
neither.

---

## 6. International transfers

We are based in the United States and our providers are based in the United
States. If you use LoveLife from outside the US, your information will be
transferred to and stored in the US. Where required for transfers out of the UK,
EEA or Switzerland, we rely on the European Commission's **Standard Contractual
Clauses** with our providers.

---

## 7. How long we keep things

| Data | Retention |
|---|---|
| Profile, photos, preferences, matches, messages | Until you delete your account |
| Swipe history | Until you delete your account (it is what stops the same person reappearing) |
| Verification selfies and their decisions | Until you delete your account |
| Push token | Until you delete your account or turn notifications off |
| Reports you filed, and reports about you | Deleted with your account, **except** that a record of a moderation decision (for example a ban) is kept without your profile data, so that a banned user cannot simply come back |
| Internal rate-limit counters | A per-day count of automated requests made for your account. It holds **no content** — just your account identifier, a date and a number — and is operational accounting rather than a record of what you did |
| Backups | Deleted data may persist in encrypted backups for a short period before those backups roll over |

---

## 8. Your rights and how to use them

### Deleting your account — you can do this yourself, right now
**Settings → Delete account.** It asks you to confirm, and then permanently
deletes your profile, photos, voice intro, matches, messages, swipes,
preferences, blocks, reports, subscription record, boosts and verification
submissions.

You do not have to email us, justify it, or wait.

**If you cannot sign in**, the same instructions — and the email route for
getting an account deleted when you have lost access to it — are published on a
public web page you can reach without an account:
**https://citylifevending.github.io/lovelife-legal/delete-account**. You
can also email **rickx888@gmail.com** from the address on your account and ask us
to delete it; we verify the request really comes from you and complete it within
30 days.

### Other rights
Depending on where you live, you have some or all of the following rights. GDPR
gives them to people in the UK, EEA and Switzerland; the CCPA/CPRA and similar US
state laws give comparable rights to residents of California and other states.

- **Access** — get a copy of the personal information we hold about you
- **Portability** — receive it in a machine-readable format
- **Correction** — fix anything inaccurate (most of it you can edit directly in
  the app)
- **Deletion / erasure** — see above; you can also ask us
- **Restriction and objection** — ask us to stop or limit certain processing
- **Withdraw consent** — for location, notifications, and the optional sensitive
  profile fields, at any time, without affecting anything done before you
  withdrew it
- **Non-discrimination** — we will not degrade the service because you exercised
  a right
- **Human review** of an automated photo or verification decision (section 3)

**To exercise any of these:** email **rickx888@gmail.com** from the email address
on your account, or tell us the phone number you signed up with. We will respond
within **30 days** (45 days for CCPA requests, extendable once where the law
allows). We may need to verify that the request really comes from you before we
act on it — for an account we can only identify by phone number, that means
sending a code to it.

You may use an authorised agent to make a CCPA request on your behalf; we will
ask for proof of authorisation.

### Complaints
If you are in the UK or EEA and think we have handled your data badly, you can
complain to your national data protection authority. We would rather you told us
first: rickx888@gmail.com.

---

## 9. Security

- All traffic between the app and our servers uses **HTTPS/TLS**.
- Data is **encrypted at rest** by our hosting provider.
- Your login session is stored in your device's **secure keychain / keystore**,
  not in ordinary app storage.
- Photos live in a **private storage bucket**. They are never served from a public
  URL — the app requests a **signed link that expires after one hour**, and only
  for photos that passed moderation.
- **Row-level security** is enforced in the database, so an account can only read
  its own private data (its push token, its subscription, its verification
  submissions) and the limited public parts of other people's profiles.
- Push tokens are deliberately stored in a separate table from profiles, so that a
  match can never read one.

No system is perfectly secure. If we discover a breach affecting your personal
data, we will notify you and the relevant regulators as required by law.

---

## 10. Children

LoveLife is strictly **18+**. You must confirm your date of birth to create a
profile, and the requirement is enforced by our servers, not just by the app — an
account with a date of birth under 18 years ago cannot be created at all.

We do not knowingly collect information from anyone under 18. If you believe a
minor is using LoveLife, report the profile in the app or email
**rickx888@gmail.com** and we will remove the account and its data.

---

## 11. Changes to this policy

If we change this policy materially, we will update the date at the top and tell
you in the app before the change takes effect. Continuing to use LoveLife after
that means you accept the updated policy.

---

## 12. Contact

**AGENTIQFLOW LLC** (a Michigan limited liability company)
Email: **rickx888@gmail.com**
Postal address: available on request by email.
