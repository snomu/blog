# Account Security & Data Privacy QuickStart

The intended audience of this document are non-technical everyday folks who prefer simple instructions over comprehensive explanations and nuance. The audience is not someone being actively targeted or surveilled. The document purpose is to harden both account security and data privacy with minimal inconvenience. The purpose is not to have the most secure and private setup possible. Two topics will be covered:

1. [Securing logins using 1Password, Passkeys, & MFA](#securing-logins-using-1password-passkeys--mfa)
2. [Minimizing data leakage using Firefox, Signal, and more](#minimizing-data-leakage-using-firefox-signal-and-more)

---

## Securing logins using 1Password, Passkeys, & MFA

**What:** Set up and use a password manager to save a different password for every login and enable passkeys/MFA where possible.

**Why:** When you use the same email/password for multiple logins, all it takes is one to be hacked for a bad actor to gain access to all your accounts. Hackers use automated scripts that will try the same user/password combination on many common sites in seconds. Passkeys/MFA further harden your logins with minimal convenience tax.

### First, set up 1Password.

1. **Sign up for 1Password.** 1Password is the password manager we will use. Download the app to your phone. Install the browser extension in your laptop browser.
2. **Choose your master password.** I recommend a series of four random words. Use [1Password’s Free Generator](https://1password.com/password-generator). Don’t use a 3rd party password generator site. Don’t think of your own words. Do omit the dashes or replace them with spaces or another character; you want the password to be easy to type. Counterintuitively, four truly random words of sufficient length is extremely secure; you don’t need numbers or special characters.
3. **Write your master password down on paper.** Seriously. No one is breaking into your apt. If you tend to lose things, write it down in a few places. It’s critical you not lose this password. You are your own worst enemy here.
4. **Print the recovery kit.** Store it with your passport, social security card, etc.
5. **Follow the setup instructions in 1Password.** Make sure 1Password is selected as your password manager in iOS/Android system settings. This will allow it to autofill in any app.

### Next we will harden security on your logins.

6. **Update an unimportant site/app.** Run through the following process on something that doesn’t matter too much. This confirms everything is working properly before proceeding with important sites. I’d do a shopping site like Amazon or Chewy.
	1. **Login.** 1Password should ask if it should save your login information. Click yes.
	2. **Change password.** Use 1Password’s “generate password” function. It should ask if you’d like to update the password you just saved when you logged in. Click yes.
	3. **Enable Passkey.** If offered, create a passkey for the site. 1Password will ask if you’d like to save it. Click yes. This is the preferred login method. It is very secure and convenient (one click).
	4. **Enable app-based MFA.** If offered, set up app-based MFA/2FA. 1Password will ask if you’d like to save the MFA. Click yes. Purists will argue that using 1Password for MFA isn’t true MFA. While I agree in concept, in practice I think this is the best method for beginners and in some ways is superior to using a separate app (domain validation).
	5. **Disable SMS-based MFA.** If you enabled Passkey or App-based MFA, turn off SMS MFA because it is not secure. Hackers can (and do) intercept SMS codes.
	6. **Logout & Login Again.** For the first few sites, make sure everything is being saved properly.
7. **Update mission critical sites.** Repeat the above process.
	1. **Primary email.** This is the most critical account to secure since resetting access to other sites will generally send an email to this account. If your email is hacked, everything else will fall with it. Write this one down on paper too even though it’s saved in 1Password, it’s that important!
	2. **Financial accounts.** Banks, 401k, investment, etc.
8. **Update the rest of your logins the next time you log in.** Instagram, Reddit, Amazon, GitHub, domain registrar, etc. You don’t need to lock everything down today, it’s okay to wait on everything else.
9. **Bonus.** 1Password is more accurately a *secrets* manager and *form filler*. You can use it to save any sensitive data. I use it for social security numbers, bank account/routing numbers, credit card numbers, etc. You can also use it to autofill any web form, like names and addresses. Very convenient!

---

## Minimizing data leakage using Firefox, Signal, and more

**What:** Minimize the amount of data that can be extracted from your online behaviors and minimize the degree to which any extracted data is associated with your identity.

**Why:** Prevent your data from being misused, exploited, or weaponized. Avoid targeted propaganda & political profiling; crime, extortion, and stalking; financial discrimination; etc.

1. **Use Firefox for browsing.** Make the following modifications:
	1. Install uBlock Origin, Privacy Badger, HTTPS Everywhere, and NoScript.
	2. Install Brave browser as a backup. Brave is built on the Chrome engine so if you encounter a site that “requires Chrome,” you can use Brave instead.
	3. Don’t use Chrome, Google extracts data about your browsing habit through it.
2. **Use Signal for texting.** The order of preference is:
	1. **Signal.** Fully end-to-end encrypted (E2EE), which means the service provider cannot see the contents of the messages. Signal was served a data subpoena in YYYY and the only data they could produce was the date an account was created and the date it last signed in. The Signal Foundation is nonprofit.
	2. **iMessage.** E2EE. Apple’s business model is centered on hardware and doesn’t rely on selling user data like Meta, Google, and Amazon. That being said, they will comply with government subpoenas.
	3. **Whatsapp.** Even though it is E2EE, Meta still extracts a rich network map with inferred relationships using message recipient, timestamp, size/length, IP address, etc.
	4. **Plain SMS.** Your telephone company and the government save a copy of every message. God knows where all this ends up.
	5. **Facebook Messenger.** Debatable if this is worse than SMS, but I personally think Meta is a greater threat than the government.
3. **Disable location & microphone permissions on your phone.** Your phone is spying on you. Follow these guides to minimize data leak.
	1. [iPhone guide]
	2. [Android guide]
4. **Compulsively lie about your identity.** Don’t use your legal name on any site except financial and health services. Don’t give out your real birthday. I use fake last names and birthdays everywhere I can. You can even do this on Amazon; as long as the address is correct it generally doesn’t matter what the name is.

---

Future topics:
- VPNs
- Masked Email (a different email for every login)
- Masked Credit Cards

i love you all <3