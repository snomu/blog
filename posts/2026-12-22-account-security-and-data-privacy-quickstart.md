# Account Security & Data Privacy QuickStart

The intended audience of this document is non-technical everyday folks who prefer simple instructions over comprehensive explanations and nuance. The audience is not someone being actively targeted or surveilled. The document purpose is to harden both account security and data privacy with minimal inconvenience. The purpose is not to have the most secure and private setup possible. Two topics will be covered:

1. [Securing logins using 1Password, Passkeys, & MFA](#securing-logins-using-1password-passkeys--mfa)
2. [Minimizing data leakage using Firefox, Signal, and more](#minimizing-data-leakage-using-firefox-signal-and-more)

---

## Securing logins using 1Password, Passkeys, & MFA

**What:** Set up and use a password manager to save a different password for every login and enable passkeys/MFA where possible.

**Why:** When you use the same email/password for multiple logins, all it takes is one to be hacked for a bad actor to gain access to all your accounts. Hackers use automated scripts that will try the same user/password combination on many common sites in seconds. Passkeys/MFA further harden your logins with minimal convenience tax.

### First, set up 1Password.

1. **Sign up for 1Password.** 1Password is the password manager we will use. Download the app to your phone. Install the browser extension in your laptop browser.
2. **Choose your master password.** I recommend a series of four random words. Use [1Password’s Free Generator](https://1password.com/password-generator). Don’t use a 3rd party password generator site. Don’t think of your own words. Do omit the dashes or replace them with spaces or another character; you want the password to be easy to type. Counterintuitively, four truly random words is extremely secure; you don’t need numbers or special characters.
3. **Write your master password down on paper.** Seriously. No one is breaking into your apt. If you tend to lose things, write it down in a few places. It’s critical you not lose this password. You are your own worst enemy here.
4. **Print the Emergency Kit.** Store it with your passport, social security card, etc. [Guide](https://support.1password.com/emergency-kit/)
5. **Follow the setup instructions in 1Password.** Make sure 1Password is selected as your password manager in iOS/Android system settings. This will allow it to autofill in any app.

### Next we will harden security on your logins.

6. **Update an unimportant site/app.** Run through the following process on something that doesn’t matter too much. This confirms everything is working properly before proceeding with important sites. I’d do a shopping site like Chewy or Kayak.
	1. **Login.** 1Password should ask if it should save your login information. Click yes.
	2. **Change password.** Use 1Password’s “generate password” function. It should ask if you’d like to update the password you just saved when you logged in. Click yes.
	3. **Enable Passkey.** If offered, create a passkey for the site. 1Password will ask if you’d like to save it. Click yes. This is the preferred login method. It is very secure and convenient (one click).
	4. **Enable app-based MFA.** If offered, set up app-based Multifactor Authentication (MFA). 1Password will ask if you’d like to save the MFA. Click yes. Most sites will offer manual Recovery Codes when you do this; make sure to save these in 1Password!
		- Note: Purists will argue that using 1Password for MFA isn’t true MFA. While I agree in concept, in practice I think this is the best method for beginners and in some ways is superior to using a separate app (domain validation).
	5. **Consider disabling SMS-based MFA.** Hackers can (and do) intercept SMS codes.
		- If SMS is the only MFA option, keep it enabled. It's still infinitely better than no MFA.
		- If you enabled Passkey or App-based MFA, you can turn off SMS MFA to close that vulnerability.
	6. **Logout & Login Again.** For the first few sites, make sure everything is being saved properly.
7. **Update mission critical sites.** Repeat the above process.
	1. **Primary email.** This is the most critical account to secure since resetting access to other sites will generally send an email to this account. If your email is hacked, everything else will fall with it. Write this one down on paper too even though it’s saved in 1Password, it’s that important!
	2. **Financial accounts.** Banks, 401k, investment, etc.
8. **Update the rest of your logins the next time you log in.** Instagram, Reddit, Amazon, Squarespace, etc. You don’t need to lock everything down today, it’s okay to wait on everything else.
9. **Bonus.** 1Password is more accurately a *secrets* manager and *form filler*. You can use it to save any sensitive data. I use it for social security numbers, bank account/routing numbers, credit card numbers, etc. You can also use it to autofill any web form, like names and addresses. Very convenient!

---

## Minimizing data leakage using Firefox, Signal, and more

**What:** Minimize the amount of data that can be extracted from your online behaviors and minimize the degree to which any extracted data is associated with your identity.

**Why:** Prevent your data from being misused, exploited, or weaponized. Avoid targeted propaganda & political profiling; crime, extortion, and stalking; financial discrimination; etc.

1. **iPhone: Use Safari for browsing.** While other browsers exist, all iOS browsers are forced to use the same core engine that Safari uses (WebKit), so benefits of 3rd party browsers are minimal for the average person.
	1. Follow [PrivacyGuides.org's Mobile Safari Hardening Guide](https://www.privacyguides.org/en/mobile-browsers/#safari-ios). Exceptions: (1) Keep "Fraudulent Website Warning" enabled and (2) skip the "Always-on Private Browsing" section.
	2. Install [AdGuard](https://apps.apple.com/us/app/adguard-ad-blocker-for-safari/id1047223162).
2. **Android & All Computers: Use Firefox for browsing.** Don’t use Chrome, Google extracts data about your browsing habits through it.
	1. Install [Firefox](https://www.firefox.com).
	2. Follow [PrivacyGuides.org's Firefox Hardening Guide](https://www.privacyguides.org/en/desktop-browsers/#firefox) (this guide is for desktop, but you can find the same settings on Android). Exceptions: (1) Skip "Sanitize on Close" and (2) skip "DNS over HTTPS" sections.
	3. Install [uBlock Origin Lite](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin-lite/).
	4. `(Optional)` Install [Brave](https://brave.com/download/) as a backup browser. Brave is built on the Chrome engine, so if you encounter a site that “requires Chrome,” you can use Brave instead. As usual, follow [PrivacyGuides.org's Brave Guide](https://www.privacyguides.org/en/desktop-browsers/#brave).
3. **Use Signal for texting.** The order of preference is:
	1. **Signal.** Fully end-to-end encrypted (E2EE), which means the service provider cannot see the contents of the messages. Signal has been [served many data subpoenas](https://signal.org/bigbrother/) over the years and the only data they can produce is the date an account was created and the date it last signed in. The Signal Foundation is nonprofit. Optional extra credit: [EFF Guide to Signal](https://ssd.eff.org/module/how-to-use-signal).
	2. **iMessage.** E2EE. Apple’s business model is centered on hardware and doesn’t rely on selling user data like Meta, Google, and Amazon. That being said, unless you turn on Advanced Data Protection, Apple can read all your messages in iCloud backups.
	3. **WhatsApp & Facebook Messenger.** Although E2EE, Meta still extracts a rich network map with inferred relationships using only metadata (message recipient, timestamp, size/length, IP address, etc).
	4. **Plain SMS.** All text is unencrypted, so assume your telephone company and the government see every message. God knows where all this ends up saved.
4. **Harden your phone's settings.** Your phone is spying on you. Minimize location tracking/etc. Follow these guides: [iPhone guide](https://ssd.eff.org/module/how-to-get-to-know-iphone-privacy-and-security-settings) and [Android guide](https://ssd.eff.org/module/how-to-get-to-know-android-privacy-and-security-settings). Focus your energy on these three sections:
	1. Enable Two-Factor Authentication on Your Apple/Google Account
	2. Audit Your Privacy Permissions
	3. Disable Ad Tracking
5. **Compulsively lie about your identity.** Don’t use your legal name on any site except where ID is verified (government, financial, insurance, employment, etc). Don’t give out your real birthday. I use fake last names and birthdays everywhere I can. You can even do this on Amazon; as long as the address is correct it generally doesn’t matter what the name is.

---

Future topics:
- VPNs
- Masked Email (a different email for every login)
- Masked Credit Cards

i love you all <3