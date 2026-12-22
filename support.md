---
layout: default
title: Support
permalink: /support/
description: Get help with Metaphrasis, its plans, and answers to common questions.
---
{% assign m = site.metaphrasis %}

# Support

Questions, problems and suggestions are welcome at
**[{{ m.contact_email }}](mailto:{{ m.contact_email }})**.

It helps to include the app version: open About in the app and tap the version
line to copy it. Say what you were doing, and which languages you were using.

## Common questions

### Does Metaphrasis work offline?

Mostly. Translation works offline once the languages it needs are on your
iPhone, and speech recognition works offline for languages your iPhone can
recognise on its own. Camera translation always works offline. Metaphrasis
Cloud, DeepL and Google need a connection, as does any language that is not
downloaded yet. The Offline plan includes everything that runs on your iPhone,
without ads or limits, and nothing that needs Metaphrasis Cloud.

### How do I add a language?

Open Settings › Languages in the app. It shows what is already on your device
and what can be downloaded.

### How do I translate text from a photo?

Tap the camera button beside the star. Point at the text and take the photo,
or pick one from your library. The text appears as the source, ready to
translate. The yellow brackets show the block of text that will be read.

### How do I hold a conversation across two phones?

Both phones need Metaphrasis and need to be near each other. On one phone,
start a new conversation and choose **Two phones**. On the other, tap **Join a
nearby conversation**. The first phone asks whether to let it join; check that
both screens show the same code, then allow it.

Allow Local Network access when iOS asks: that is how the phones find each
other. Conversations across two phones, and with AirPods, need a paid plan:
Offline, Basic or Premium.

### What is a Private conversation?

A conversation started as **Private** keeps everything on the phone: speech is
recognised on the device, and no cloud engine or cloud voice is used. A
language your iPhone cannot recognise on its own is typed instead.

### How do I get a more natural voice?

Open Settings › Voices in the app and choose a language. Enhanced and Premium
voices sound far better than the default, and are downloaded in the iPhone's
own Settings app (search for "Voices"). The language's screen in Metaphrasis
explains where. On Premium, the same screen also offers four Metaphrasis Cloud
voices for each language.

### Why do DeepL and Google need my own API key?

They are paid services, billed to your own account with them. Metaphrasis adds
nothing to their price. Add a key at the bottom of Settings › Translation, then
choose which engine translates at the top of the same screen.

### Can translations be read in my own voice?

Yes, on any plan, with your own ElevenLabs account. Clone your voice at
elevenlabs.io (cloning needs a paid ElevenLabs plan), create an API key there
with the Text to Speech and Voices (read) permissions, and add it in Settings ›
Voices. Then choose your voice for each language. ElevenLabs reads it in
languages you don't speak too. The text goes from your iPhone straight to
ElevenLabs and is charged to your account; it never passes through us.

### Metaphrasis can't hear me

Check that it has access to the microphone and to speech recognition, in the
iPhone's Settings app under Metaphrasis.

## Plans and subscriptions

The [Plans]({{ '/plans/' | relative_url }}) page compares Free, Offline,
Basic and Premium.

### How do I subscribe, change or cancel a plan?

In the app, open Settings › Usage and Plan. Subscriptions are handled by the
App Store: **Manage Subscription** there opens your App Store subscriptions,
where you can change or cancel a plan. A cancelled plan lasts until the end of
the period you paid for.

### How does the free trial work?

New subscribers can try Basic free for 3 days, once per Apple ID. Cancel at
least 24 hours before the trial ends if you don't want it to become the paid
Basic subscription you chose, weekly or monthly. Offline has no free trial.

### I bought a plan but the app still shows Free

Open Settings › Usage and Plan and tap **Restore Purchases**, signed in with
the Apple ID you bought it with.

### How do I get a refund?

Refunds are made by Apple. Request one at
[reportaproblem.apple.com](https://reportaproblem.apple.com).

### My allowance ran out

Settings › Usage and Plan shows how much of each Basic or Premium allowance
is left. Offline has none: everything it includes runs on your iPhone. When one
runs out, Metaphrasis uses the engines on your iPhone until the plan renews,
and Metaphrasis Cloud comes back on its own then.

### How do I turn cloud speech recognition on or off?

On Basic and Premium it is on from the start, in translation and in
conversations. Switch **Metaphrasis Cloud** off, or on again, in Settings ›
Speech Recognition. A Private conversation never uses it.

## Report an ad {#report-an-ad}

The Free plan shows ads from Google. If you see an ad that is offensive,
misleading or inappropriate, email
[{{ m.contact_email }}](mailto:{{ m.contact_email }}) with:

- a screenshot of the ad, if you can take one;
- roughly when you saw it, and where in the app (before a conversation, or
  between translations);
- what the ad was for, or the advertiser's name.

We pass it to Google and block the advertiser where we can.

## Your data

Metaphrasis has no account, so most of what it knows stays on your iPhone and
is removed when you delete the app. To ask about or delete what Metaphrasis
Cloud keeps about your subscription, email
[{{ m.contact_email }}](mailto:{{ m.contact_email }}) with the **Order ID** from
your App Store receipt email. The [Privacy Policy]({{ '/privacy/' | relative_url }})
explains what is kept and for how long.

## Policies

- [Privacy Policy]({{ '/privacy/' | relative_url }})
- [Terms of Use]({{ '/terms/' | relative_url }})
