# BurgerBurn Privacy Policy

**Effective date:** December 22, 2026
**Last updated:** December 22, 2026

BurgerBurn ("BurgerBurn," "we," "us," or "our") is an iPhone app made by Douglas Handley. This policy explains what information the app uses, why, who it may be shared with, and the choices and rights you have.

We wrote this in plain English on purpose. Please read it before you use the app.

**Before using BurgerBurn, every user — both free and paid — must accept this Privacy Policy and the Terms of Use on the first-launch agreement screen.** Using BurgerBurn constitutes agreement to the collection and use of de-identified visit survey insights described in this policy. Users who do not agree cannot use the app.

---

## 1. The short version

- **You must accept this policy and the Terms of Use to use BurgerBurn.** This applies to every user, both free and paid, on the first-launch agreement screen. Using BurgerBurn constitutes agreement to the collection and use of de-identified visit survey insights described in this policy. Users who do not agree cannot use the app.
- **Location matching stays on your phone.** BurgerBurn uses your location in the background ("Always") to notice when you stop at a fast food restaurant and then send you a notification. That matching happens on your iPhone. We do not receive a continuous personal GPS trail.
- **Visit surveys are logged in de-identified form.** Whenever you answer a visit survey — whether you ate there, stopped without eating, or were just driving by — BurgerBurn logs a de-identified survey event with the restaurant chain, survey outcome, notification mode, date and time details, and restaurant location details from our OpenStreetMap dataset. These logs do not include your name, email address, @username, phone number, account ID, or continuous personal GPS trails.
- **A profile is optional.** You can use restaurant alerts without one. If you create a profile, we collect your email address, which you confirm with a one-time code, plus a display name, a unique @username, and an optional bio.
- **Friends can send each other roasts.** If you add friends, we store your friend connections and the roasts you send and receive. Friends are not told where you were or which restaurant you stopped at.
- **We may aggregate and analyze de-identified survey responses, and we may license or sell aggregated, de-identified insights** (for example, store-level or area-level fast-food visit and conversion trends, subject to minimum-count aggregation thresholds) to third-party businesses and partners. BurgerBurn never sells individual-level location data or personal contact details.
- **You can delete your account in the app** at any time from **Friends > Profile > Delete account**.
- **BurgerBurn is for people 17 and older.**

---

## 2. Information we use

### 2.1 Location (used on your device)

- To notice when you stop at a fast food restaurant, BurgerBurn asks for permission to use your location **Always**, with **Precise Location** on. You choose whether to grant it in iOS.
- The app uses Apple's iOS geofencing. It watches the fast food restaurants nearest to you. When your phone enters one of those areas and stays for about a minute, the app sends you a local notification.
- **This matching happens on your iPhone.** Your location is compared with restaurant locations stored in the app. We do not receive a continuous personal GPS trail.
- When you answer a visit survey, BurgerBurn logs de-identified restaurant location details from our OpenStreetMap dataset, as described in Section 2.8. That log is not a record of your personal GPS trail.
- You can turn location off at any time in **iOS Settings > BurgerBurn > Location**. If you do, background alerts will stop working.

### 2.2 Information stored on your device

The app keeps some things on your phone so it works, for example:
- Your settings, such as the tone you picked (Nice, Mean, or Savage), which chains to watch or hide on the map, and whether you've agreed to the Savage mode warning.
- A record of your recent stops and your answers to the visit survey (whether you ate there, stopped without eating, or were just driving by).
- A short local record of recent alerts, used to avoid sending you repeats.
- Incoming friend roasts, copied to your phone so they can show up in a notification even with a weak signal, along with your friend roast settings (paused, muted friends, and roasts you reported).
- A profile you save on the phone, if cloud accounts are not connected.

Local copies of this information stay on your phone. When you answer a visit survey, BurgerBurn also logs a de-identified survey event, as described in Section 2.8.

### 2.3 Account and profile information

A profile is optional. If you choose to create one, we collect:
- **Email address**, which you confirm with a one-time code sent to that email. There is no password.
- **Display name**, the name shown on your profile.
- **Username**, a unique @username that friends use to find you.
- **Bio**, an optional short note, such as a goal.

Other signed-in users can see your display name, @username, and bio when they search for your @username or when you are connected as friends or through a friend request. **Your email address is not shown to other users.**

When cloud accounts are connected, account information is stored with **Supabase**, a cloud database provider that hosts data for us under contract. If cloud accounts are not connected, a profile you save stays on your phone. You don't need an account to use restaurant alerts.

### 2.4 Friends and friend roasts

You can add friends by searching for their @username and accepting or declining friend requests. Accepted friends can send each other custom roasts (up to 180 characters), optionally tagged for one of the 27 chains the app watches. When you stop at a restaurant, a roast a friend sent you may appear in your notification.

For this, we store:
- **Friend connections and requests**, including who sent a request and whether it was accepted.
- **Friend roasts**: who wrote the roast, who it was sent to, the text, the optional chain it was written for, and when it was sent.
- **Reports and blocks**: if you report a roast, we store who reported it, which roast, and an optional reason. If you block someone, we store who blocked whom.

**Friends are not told where you were or which restaurant you stopped at.** The chain tag on a roast is chosen by the person who writes it. Your location and stop history are not shared with friends. When you answer a visit survey, BurgerBurn may log a de-identified survey event as described in Section 2.8. That event does not identify you to friends and does not include your name, email address, @username, phone number, or account ID.

You can pause friend roasts, mute or remove a friend, block a user, and report a roast in the app. See the Terms of Use for our rules about content people write.

### 2.5 Purchases

Subscriptions and roast packs are sold through Apple's in-app purchase system. **Apple handles your payment details. We never see your card number.** Apple may tell us that a purchase or subscription is active so we can unlock paid features.

### 2.6 Analytics and crash reports

We may use analytics and crash-reporting tools to understand how the app is used and to fix bugs. These tools may collect things like device type, iOS version, app version, which screens you use, and crash details. If we use any tool that collects location or other personal information, we'll update this policy and the App Store privacy label first.

### 2.7 Restaurant data

Restaurant locations come from **OpenStreetMap**. © OpenStreetMap contributors. The data is available under the Open Database License (ODbL): https://www.openstreetmap.org/copyright. The app includes 68,853 US drive-thru fast food locations from 27 chains. The restaurant list is available under the ODbL on our [Restaurant data](data.html) page. The app does not send your location to OpenStreetMap.

### 2.8 De-identified visit survey insights

Whenever a user answers a visit survey in BurgerBurn — whether they ate there, stopped without eating, or were just driving by — BurgerBurn logs a **de-identified** survey event containing:
- Restaurant chain
- Survey outcome (`ate there`, `stopped, didn't eat`, or `just driving by`)
- Notification mode (`Nice`, `Mean`, `Savage`, and whether a friend roast fired)
- Date, day of week, and local hour
- Restaurant location details from our OpenStreetMap dataset (city, state, postal code, and specific store address or intersection when available)

These survey logs **do not** include the user's name, email address, `@username`, phone number, account ID, or continuous personal GPS trails.

This logging applies to free and paid users. It is part of using BurgerBurn after you accept this Privacy Policy and the Terms of Use on the first-launch agreement screen.

---

## 3. How we use information

We use information to:
- Send you alerts when you stop at a fast food restaurant, in the tone you chose.
- Create and manage your account and profile, and verify your email with a one-time code.
- Let friends find each other, manage friend requests, and deliver friend roasts.
- Review reports of abusive roasts and enforce our content rules.
- Keep paid features working after a purchase.
- Fix bugs, improve the app, and keep it secure.
- Log de-identified visit survey events, as described in Section 2.8.
- Aggregate and analyze de-identified survey responses, and create aggregated, de-identified insights, as described in Section 4.
- Follow the law and enforce our Terms of Use.

---

## 4. De-identified visit survey insights: aggregation, licensing, and sale

We want to be upfront about this.

**What we log.** Whenever a user answers a visit survey in BurgerBurn, we log a de-identified survey event as described in Section 2.8.

**What we may do.** BurgerBurn may aggregate and analyze these de-identified survey responses. BurgerBurn may license or sell **aggregated, de-identified insights** (for example, store-level or area-level fast-food visit and conversion trends, subject to minimum-count aggregation thresholds) to third-party businesses and partners.

**How we protect you when we do it.**
- The insights are **aggregated**, meaning they combine data from many survey events.
- They are **de-identified**, meaning they don't include names, emails, @usernames, phone numbers, account IDs, device IDs, or anything else meant to identify you.
- We use **minimum-count aggregation thresholds**: we won't publish, license, or sell an insight unless enough survey events are included, so that no one person stands out.
- BurgerBurn **never sells individual-level location data or personal contact details**, and we don't sell lists of users or their identities.

**Your agreement.**
- Before using BurgerBurn, every user, both free and paid, must accept this Privacy Policy and the Terms of Use on the first-launch agreement screen.
- Using BurgerBurn constitutes agreement to the collection and use of de-identified visit survey insights described in this policy.
- Users who do not agree cannot use the app.

**A note on the law.** Some US state privacy laws define "sell" and "share" broadly. Even when data is aggregated and de-identified, we prefer to disclose this openly.

---

## 5. Who we share information with

We share information only as described here:
- **Service providers** who help us run the app, such as Supabase for account, profile, friend, and friend roast storage, providers that store de-identified visit survey logs, and any analytics or crash-reporting providers we add. They may use information only to provide services to us.
- **Apple**, for in-app purchases, subscriptions, and App Store services.
- **Other users and friends.** Your display name, @username, and bio can be seen by signed-in users who search for your @username. Friends you accept can see your profile and the roasts you send them. As explained in Section 2.4, friends are not told where you were or which restaurant you stopped at.
- **Partners and healthy brands through referral or affiliate links.** If you tap a link to a partner, that partner may see that you came from BurgerBurn. We do not give partners your name, contact details, or location.
- **Buyers and licensees of aggregated, de-identified insights**, but only as described in Section 4.
- **Legal and safety reasons.** We may disclose information if the law requires it, to protect our rights or users' safety, or as part of a merger, sale, or transfer of the business. If that happens, this policy still applies to your information.
- **With your permission**, in any other case.

We do not use third-party advertising SDKs today. If that changes, we'll update this policy.

---

## 6. Your choices

- **Agreement:** every user, both free and paid, must accept this Privacy Policy and the Terms of Use on the first-launch agreement screen before using BurgerBurn. Users who do not agree cannot use the app.
- **Location:** change or turn off location access in iOS Settings > BurgerBurn > Location.
- **Notifications:** turn them off in iOS Settings > BurgerBurn > Notifications.
- **Tone:** choose Nice, Mean, or Savage. Savage is off until you opt in after reading its warning.
- **Profile:** edit your display name, @username, and bio in the app, or use the app without a profile.
- **Friend roasts:** pause friend roasts, mute or remove a friend, block a user, or report a roast, all in the Friends tab.
- **Account deletion:** delete your account in the app from **Friends > Profile > Delete account**. The app asks you to confirm. Deleting your account permanently removes your profile, your friend connections and requests, the friend roasts you sent or received, your reports and blocks, and your sign-in from our systems, except where we must keep something for legal reasons or as permitted for de-identified or aggregated data. Deleting the app from your phone removes the information stored on your device.

---

## 7. Your privacy rights (US state laws)

Depending on where you live, laws such as the California Consumer Privacy Act, as amended by the CPRA, and similar laws in other states may give you the right to:
- **Know** what personal information we collect, use, and disclose.
- **Access** a copy of your personal information.
- **Correct** inaccurate personal information.
- **Delete** your personal information.
- **Opt out of the sale or sharing** of your personal information, and limit the use of sensitive personal information such as precise geolocation.
- **Not be treated differently** for using your privacy rights.

Precise location is treated as "sensitive personal information" under some of these laws. Location matching for alerts happens on your device. We do not receive a continuous personal GPS trail. De-identified visit survey logs include restaurant location details from our OpenStreetMap dataset, as described in Section 2.8.

**How to use your rights:** use the in-app account deletion and privacy settings, or email us at meanitfr.support@gmail.com. We may need to verify that you are the person the request is about. You may use an authorized agent where the law allows. We'll respond within the time the law requires.

**Do Not Sell or Share.** BurgerBurn never sells individual-level location data or personal contact details. We may license or sell aggregated, de-identified insights as described in Section 4. You can email us at meanitfr.support@gmail.com with the subject "Do Not Sell or Share."

---

## 8. Children

BurgerBurn is not intended for anyone under 17. We do not knowingly collect personal information from children under 13, or from anyone under 17. If you believe someone under 17 has given us personal information, contact us at meanitfr.support@gmail.com and we'll delete it.

---

## 9. How we protect information

We use reasonable technical and organizational measures to protect information, such as encrypted connections, database access rules that limit who can see each record, and access controls with our service providers. No system is completely secure, though, so we can't guarantee security. Please keep your email account secure, because your one-time sign-in codes go there.

---

## 10. How long we keep information

- **On your device:** settings, stop records, cached friend roasts, and alert records stay until you change them, clear them, delete your account, or delete the app.
- **Account and profile information:** kept while your account is active, then removed when you delete your account, unless the law requires us to keep it longer.
- **Friend connections, friend roasts, reports, and blocks:** kept while your account is active. When you delete your account, your friend connections, the roasts you sent or received, and your reports and blocks are removed. You can also delete a roast you wrote. Reports of abusive content may be kept for a limited time if needed to enforce our rules or as the law requires.
- **De-identified visit survey logs:** kept in de-identified form. These logs do not include your name, email address, @username, phone number, account ID, or continuous personal GPS trails.
- **Aggregated insights:** kept in de-identified, aggregated form, which doesn't identify you.

---

## 11. Changes to this policy

We may update this policy as the app changes. If we make a material change, we'll tell you in the app or by email before it takes effect, and we'll update the "Last updated" date above. If a change affects how we use location or de-identified visit survey insights, we'll ask you to accept the updated policy again where the law requires it.

---

## 12. Contact us

Douglas Handley
Email: meanitfr.support@gmail.com

---

*Restaurant data © OpenStreetMap contributors, available under the Open Database License (ODbL).*
