---
title: Publishing an App
sidebar_position: 92
hide_title: true
categories: ios, android, app store, google play, revenuecat, gcp, subscriptions, expo
---

# Publishing an App With a Subscription: The Checklist

Writing the app is the part you planned for. Then come two stores, two sets of forms, a bank account, a signing key you must never lose, and a Google Cloud project whose only job is to let one service talk to another.

This is the list I wish I had when I published mine, in the order I would do it now. It covers the **App Store**, **Google Play**, and a monthly subscription through **RevenueCat**, with the **Google Cloud** setup that Android needs. My app is built with Expo, but the console steps are the same for any framework. Menus move, so treat the paths as of December 2026.

**Publishing a free app?** Do parts 1 to 6, part 7 if it has accounts, and then 12 and 13. Come back for the rest when you want to sell something.

Where the stores ask for the same thing, the two steps sit side by side. The boxes can be ticked, and your browser remembers them.

<Checklist />

![The app buys from the stores, the stores tell RevenueCat, and RevenueCat tells your server](/publish-app/overview.svg)

---

## Start These First

These wait on somebody else. Start them before you need them.

| What | How long | Blocks |
|---|---|---|
| D-U-N-S number, for a company account | days, sometimes weeks | both developer accounts |
| Apple and Google developer accounts | a day or more | everything |
| Bank and tax details, both stores | days | selling anything |
| Apple's trader status check | days | being listed in the EU |
| Closed test, for new personal Google accounts | at least 14 days | Google Play production |
| Google applying the service account's permissions | up to 36 hours | Android purchases in RevenueCat |

---

## 1. Accounts

- [ ] **Decide: personal or company.** The store shows this name. A company needs a D-U-N-S number, which is free.

<Stores>

- [ ] **Apple Developer Program**, 99 dollars a year
- [ ] **Google Play Console**, 25 dollars once
- [ ] Two-factor sign-in on the Apple account
- [ ] Two-factor sign-in on the Google account
- –
- [ ] **New personal account?** Plan a closed test with at least 12 testers, opted in for 14 days in a row. It comes before production. Company accounts are exempt.

</Stores>

- [ ] **<ServiceIcon name="revenuecat" /> RevenueCat**, free until you track 2,500 dollars in a month, then 1%
- [ ] **<ServiceIcon name="googlecloud" /> A Google Cloud project**, for Google sign-in and for RevenueCat's access to Play

---

## 2. Decide What Can't Be Changed

- [ ] **Bundle ID and package name**, such as `com.example.app`. Use the same one on both. It is permanent after the first upload.
- [ ] **Store name**, 30 characters at most
- [ ] **Free or paid.** On Google Play a free app can never become a paid one. Purchases inside a free app can be added later.
- [ ] **Product IDs.** They can't be renamed or reused, so name them after what they are, not after today's marketing. The name people see can change.

---

## 3. A Website With Two Pages

- [ ] **Privacy policy**: what you collect, why, where it is stored, for how long, and who else gets it
- [ ] **Support page** with a working contact address
- [ ] **How to delete an account**, on the web, if the app has accounts. Google asks for that link.
- [ ] **Keep the addresses stable.** Both stores point at them.

---

## 4. Signing and Building

<Stores>

- [ ] Register the **App ID**
- [ ] Choose the **package name**. The first upload fixes it.
- [ ] Let **Xcode manage** the certificate and the profile
- [ ] Create an **upload key** outside the project, and **back up the key and its passwords**
- Apple signs what people install
- [ ] Use **Play App Signing**: Google keeps the real signing key, yours only proves the upload is from you
- [ ] Build an **archive** and upload the IPA
- [ ] Build an **App Bundle** (`.aab`), not an APK
- [ ] Write a clear reason for **each permission**, such as the microphone
- [ ] **Remove permissions** you don't use. Frameworks add some without asking.
- [ ] Raise the **build number** for every upload
- [ ] Raise the **version code** for every upload
- [ ] Answer the **encryption question** in the build, so you aren't asked each time. Ordinary HTTPS is exempt.
- –

</Stores>

- [ ] Keep keys and passwords **out of Git**

Neither store accepts a build number it has already seen, even from a build you threw away.

---

## 5. Set Up the App in Each Store

<Stores>

- [ ] **Create the app**: name, language, bundle ID, SKU
- [ ] **Create the app**: name, language, app or game, free or paid
- [ ] **App Privacy**: what you collect, and whether it is linked to the user
- [ ] **Data safety**: what you collect and share, and the account deletion address
- [ ] **Privacy policy** address, on the App Privacy page
- [ ] **Privacy policy** address, under App content
- [ ] **Age rating** questions
- [ ] **Content rating** questions
- [ ] "Made for Kids": **no**, unless it really is. It can't be undone.
- [ ] **Target audience.** Including children under 13 brings in a much stricter set of rules.
- [ ] **Sign-in details** for the reviewer, or a note that any Apple ID works
- [ ] **App access**: an account for the reviewer that works without a second step
- [ ] **Content rights**: do you show anything that isn't yours?
- [ ] **Ads** and **advertising ID**
- [ ] **Price and countries**
- [ ] **Countries**
- [ ] **Digital Services Act**: say whether you are a trader. Without it you aren't listed in the EU. A trader's address, phone and email are shown on the store page, so use the company's.
- [ ] **Contact details.** The email is public here too.

</Stores>

---

## 6. The Store Page

<Stores>

- [ ] Name (30 characters) and subtitle (30)
- [ ] Name (30 characters) and short description (80)
- [ ] Description (4,000)
- [ ] Full description (4,000)
- [ ] Keywords (100) and promotional text (170)
- [ ] Your search words, in the description. There is no keyword field.
- [ ] **Screenshots** in **exactly** the size the slot asks for. An image that is too big is rejected, not shrunk.
- [ ] **2 to 8 screenshots**, taken on Android and not from your iPhone set
- The icon comes from the build
- [ ] Icon, 512&nbsp;×&nbsp;512, and a feature graphic, 1024&nbsp;×&nbsp;500
- [ ] Category
- [ ] Category and tags
- [ ] Support address
- [ ] Contact email and website
- [ ] What's new
- [ ] Release notes
- [ ] **Review notes**: what the app does, how to reach each part, how to sign in, which outside services it uses
- –
- [ ] A **screen recording** from a real iPhone
- –

</Stores>

> My first iPhone version came back with a request for a screen recording and fuller notes. It was approved about 90 minutes after I sent them, so send them from the start.

---

## 7. Sign-In

Only ask where it is needed. If most of the app works without an account, let it.

<Stores>

- [ ] Turn on **Sign in with Apple** for the App ID
- [ ] **<ServiceIcon name="googlecloud" /> Consent screen** in Google Cloud: app name, support email, privacy policy, your domain
- [ ] Use **Apple's own button**
- [ ] Ask only for `openid`, `email` and `profile`, which need no extra verification
- –
- [ ] Set the consent screen to **In production**. In testing, only the people you list can sign in.
- [ ] Your server checks the token against the **bundle ID**
- [ ] Create a **web client**. Your server checks the token against its ID.
- –
- [ ] Create an **Android client for each signing key**: the Play signing key, your upload key and the debug key
- [ ] **Account deletion inside the app**
- [ ] **Account deletion inside the app**, and on the web

</Stores>

> On Android, `DEVELOPER_ERROR` at sign-in means a missing fingerprint. The one people forget is the **Play signing key**, found in Play Console under App integrity: sign-in works on your desk and fails for everyone who installs from the store. After a key upgrade, Play can sign with two keys, and you need a client for each.

---

## 8. Get Ready to Be Paid

<Stores>

- [ ] **Paid Apps Agreement.** It must say *Active*. Until then, no price loads in the app.
- [ ] **Payments profile** for the company
- [ ] **Bank account**
- [ ] **Bank account**, verified with a small test deposit. Copy the amount exactly from the statement, since a few wrong tries lock it.
- [ ] **Tax forms**
- [ ] **Tax details**, or the payouts are held
- [ ] Apply for the **Small Business Program**: 15% instead of 30%. It isn't automatic.
- –

</Stores>

> Google lowered its fees in 2026. In the US, the UK and the EEA, subscriptions now cost 10%, plus 5% for using Google's own billing.

---

## 9. RevenueCat and Google Cloud

RevenueCat gives you one way to buy on both phones, and one place that knows who has paid. The work is in connecting it.

**<ServiceIcon name="revenuecat" /> The RevenueCat project**

- [ ] Create the project with **two apps**, one per store
- [ ] An **entitlement**: what the buyer gets
- [ ] An **offering** with a monthly package: what the app shows
- [ ] The **public SDK keys** go in the app. They aren't secrets.
- [ ] The **secret API key** stays on your server

**Connect each store**

<Stores>

- –
- [ ] **<ServiceIcon name="googlecloud" /> Google Cloud:** turn on the **Google Play Android Developer API** and the **Pub/Sub API**
- [ ] **In-App Purchase key** (`.p8`), from Users and Access → Integrations. Upload it to RevenueCat.
- [ ] **<ServiceIcon name="googlecloud" /> Service account** in Google Cloud, with a JSON key. Upload it to RevenueCat.
- [ ] **App Store Connect API key**, if RevenueCat should create and read your products
- [ ] In Play Console → Users and permissions, invite the service account: **view financial data**, **manage orders and subscriptions**, and **manage store presence** if RevenueCat should create products
- –
- [ ] **Wait.** One of RevenueCat's three checks stayed red for ten hours with everything set up right. It can take 36.
- [ ] **Live notifications:** paste RevenueCat's address into App Store Server Notifications, for production and sandbox
- [ ] **<ServiceIcon name="revenuecat" /> Live notifications:** in RevenueCat, press **Connect to Google** and copy the topic's full name
- –
- [ ] **<ServiceIcon name="googlecloud" /> Google Cloud:** under Pub/Sub → the topic → Permissions, give `google-play-developer-notifications@system.gserviceaccount.com` the role **Pub/Sub Publisher**
- –
- [ ] In Play Console → Monetization setup, paste the topic name and **send a test notification**

</Stores>

> "Test notification couldn't be sent" means the Publisher role is missing. RevenueCat made the topic for me, but not that permission.

---

## 10. The Product

<Stores>

- –
- [ ] **Upload a build with Google's billing library** to internal testing. RevenueCat's SDK brings the library. Until then, the Subscriptions page in Play Console stays empty.
- [ ] A **subscription group**, and the subscription in it
- [ ] A **subscription** with a **base plan**: monthly, renewing by itself
- [ ] Price, and the prices in other countries
- [ ] Price and countries. You can start with one and add more.
- [ ] Display name and description, in each language
- [ ] Name and benefits, in each language
- [ ] A **review screenshot** of the paywall
- [ ] Make the base plan **active**

</Stores>

- [ ] **<ServiceIcon name="revenuecat" /> RevenueCat:** attach both products to the **same entitlement** and the **same package**

---

## 11. The App and the Server

**The paywall must show**

- [ ] The **price from the store**, never one you typed in
- [ ] The period, what is included, and that it renews by itself
- [ ] **Restore purchases**
- [ ] Links to the **terms of use** and the **privacy policy**
- [ ] Nothing about paying somewhere else, unless you have read both stores' current rules for your countries

**In the app**

- [ ] Start RevenueCat **after sign-in, with your own user ID**. The purchase then follows the account to a new phone.
- [ ] Handle cancelled, pending and already bought
- [ ] When someone deletes their account, say that the **subscription goes on until they cancel it in the store**, and link there

**On the server**

- [ ] A **webhook** from RevenueCat, with a secret in the `Authorization` header
- [ ] When it fires, **ask RevenueCat for the current state** instead of trusting the message
- [ ] Store when the access **ends** and compare it with the clock, so a lost message can't leave the door open
- [ ] **The server decides** who has access. The app only shows the answer.
- [ ] Accept **sandbox purchases** in production. Apple's reviewers buy with them.

**Forms that change when you start selling**

<Stores>

- [ ] App Privacy: add **purchase history** and **coarse location**, since RevenueCat works out the country
- [ ] Data safety: add **purchase history** and **approximate location**, for the same reason
- [ ] Description: a link to the **terms of use**
- [ ] Content rating: **digital purchases, yes**

</Stores>

- [ ] The privacy policy: name **RevenueCat**

---

## 12. Test It Like a Customer

<Stores>

- [ ] Upload to **TestFlight**
- [ ] Upload to **internal testing** and tick the list of testers
- [ ] Add testers. Your own team needs no review; others do.
- [ ] Each tester must **open the invitation link and accept**, with the same account the Play Store uses
- Purchases in TestFlight are free
- [ ] Add the same people under **License testing**, or they pay real money
- [ ] Install from TestFlight
- [ ] Install **from Play**. A build copied to the phone can't buy.
- [ ] Buy
- [ ] Buy, once the sheet says **"Test card, always approves"**

</Stores>

**Then, on both**

- [ ] What you bought opens
- [ ] Let it run out, and the paywall is back. Test subscriptions renew in minutes, not months.
- [ ] Delete the app, install it again, and what you bought is still there
- [ ] Delete the account
- [ ] Everything again on a **real phone**, with the build you are going to publish

> Still seeing the old version or the old name on Android? It is usually the Play Store's cache. Clear it and force stop the app.

---

## 13. Release

**Before**

- [ ] The **server is up**, and stays up while the app is in review
- [ ] The build has the right **keys and addresses**, and none of the ones from development
- [ ] The new **privacy policy** is published

**In the stores**

<Stores>

- [ ] Pick the tested build on the version page
- [ ] **Promote** the tested release to production. Uploading it again gives "version code already used".
- [ ] Add the **subscription to the version page**. The first one is reviewed together with the app.
- [ ] Check that the base plan is active in the countries you release to
- [ ] Choose **manual release**, at least the first time
- [ ] Turn on **managed publishing** if you want to choose the moment
- [ ] Submit, and watch your email. Reviewers ask questions there.
- [ ] Send for review. The first one usually takes a few days.

</Stores>

**After**

- [ ] **Install it from the store** yourself
- [ ] Commit the new build numbers, and write down what you did

---

## What It Costs

| Item | Cost |
|---|---|
| <ServiceIcon name="appstore" /> Apple Developer Program | 99 dollars a year |
| <ServiceIcon name="googleplay" /> Google Play Console | 25 dollars, once |
| D-U-N-S number | 0 |
| <ServiceIcon name="revenuecat" /> RevenueCat | 0 up to 2,500 dollars a month, then 1% |
| <ServiceIcon name="googlecloud" /> Google Cloud, for sign-in and notifications | normally 0 for a small app |
| <ServiceIcon name="appstore" /> Apple's share | 30%, or 15% in the Small Business Program |
| <ServiceIcon name="googleplay" /> Google's share of a subscription | 10%, plus 5% with Google's billing (US, UK and EEA) |

---

## If You Remember Only Five Things

1. **Start the bank, tax and company checks on day one.** No code makes them faster.
2. **IDs are forever.** Names aren't.
3. **Back up the upload key.**
4. **Upload an Android build with billing early.** A lot of Play Console is hidden until you do.
5. **Let the server decide who has paid.**

Write down what you did along the way. The second app is mostly copying.
