# Core principles:

1) Software changes. Clarity about what you can protect and how you can protect it will serve you well even as the individual tools evolve. 

2) There are a lot of good questions you can ask about [how to choose tools](https://ssd.eff.org/en/playlist/online-security-veteran#choosing-your-tools). Don't let all those questions stand in the way of getting started. 

3) Threat modeling is smart and it is worth thinking about your specific circumstances, but you should also keep in mind that normalizing privacy and encryption goes a long way towards making it possible for other people to communicate securely. 

1. Using software builds community around software and community is core to success. The more people there are using a particular tool, the more usable it is. If you don't believe me, [I can explain](http://velociraptor.info/notes/wp-content/uploads/2010/09/foss.pdf).
2. If the only people bothering with encryption are dissidents who have something to hide, then encryption itself is a sure sign that you're up to no good. You can protect other people's right to dissent by encrypting your own mundane conversations. 

## Fairly Current Guides to Getting Started
* [Surveillance Self-Defense Against the Trump Administration](https://theintercept.com/2016/11/12/surveillance-self-defense-against-the-trump-administration/), Micah Lee, _The Intercept_, November 2016
* [A 70-Day Web Security Action Plan for Artists and Activists Under Siege](https://medium.com/@TeacherC/90dayactionplan-ff86b1de6acb) Candace Williams, November 2016 *I don't actually know a ton about Candace, but the suggestions in this post are definitely worth considering.*
* [Securing Your Digital Life Like a Normal Person](https://medium.com/@mshelton/securing-your-digital-life-like-a-normal-person-a-hasty-and-incomplete-guide-56437f127425#.dzjoen91g) Martin Shelton, November 2016. *Martin is an [OpenNews Fellow at NY Times/Coral](https://opennews.org/what/fellowships/2016meet/#martin) who is working on a PhD on how journalists manage information security.*

### Other resources
* [Best Practices for Conducting Risky Research and Protecting Yourself from Online Harassment](http://datasociety.net/output/best-practices-for-conducting-risky-research/) is, as the title suggests, written for researchers and focused on harassment, but it includes excellent resources on protecting from doxxing. October 2016
* [Tinfoil Press](https://tinfoil.press/) is a wide ranging message board network that covers surveillance topics.
* [Security in a Box](https://securityinabox.org/en) is a great collection of resources and context, but keep an eye on publication dates. Some of their content is not super current.
* [Surveillance Self Defense](https://ssd.eff.org/) is the EFF's modular guide. It's a little hard to find specific information, but they have a lot of great resources. 
* [Susan McGregor's Digital Security for Journalists](https://www.gitbook.com/book/susanemcg/digital-security-for-journalists/details) is journalism focused and provides a lot of great context, *but* it was published in June of 2014 and hasn't been updated since. Excellent for context and framework, but consider the possibility that there might be better options for actual tools. 
* Violet Blue's [Smart Girl's Guide to Privacy](http://smartprivacy.tumblr.com/) is actually a book. I haven't looked at it but it comes highly recommended. 
* I haven't watched Jonathan Stray's [Pratical Digital Security for Journalists](https://www.youtube.com/watch?v=kcHTFnwpngY) but someone called it "awesome," so. 

### Resources for Trainers
* [Level Up](https://level-up.cc/) has great curricula pieces you can adapt, mix, match.
* [Digital Security training resources for security trainers, Winter 2016 Edition](https://medium.com/@geminiimatt/security-training-resources-for-security-trainers-winter-2016-edition-4d10670ef8d3#.f0q38wnwc)
* [Tactical Tech’s Training Curriculum](https://myshadow.org/train)

## Basic Hygiene
*Tip of the Week:* If you haven't tackled the basics, start there.

_a:_ Set up two factor authentication for most services, _b:_ make sure that you're updating your operating system and installed software regularly, _c:_ install [Privacy Badger](https://www.eff.org/privacybadger) or an ad blocker. _d:_ Make sure there's a lock on your phone screen. 



## Get Signal
*Tip of the Week:* Text messages are really easy to encrypt.

That's easy. Just do it. I find it hard to use for calls (they get choppy) but for SMS there's no reason not to. Plus, normalizing encryption for mundane conversations makes it a lot easier to protect dissent.

## Doxx Yourself
*Tip of the Week:* Doxx yourself before someone else does. 

Look yourself up on [Intelius](https://www.intelius.com/), Pipl, [PeekYou](http://www.peekyou.com/), [Spokeo](http://www.spokeo.com/) to get a sense of what is out there.

And then a few other places to take stock: what is public in your ...
+ Facebook account? 
+ WHOIS records (if you own a domain). I changed the domains I own so that my home address is not attached to them. 

There are some things you can't hide. Voter registration is public information, as are many real estate registries.

<https://www.privacyrights.org/> is a good resource, especially their list of [People Search & Data Brokers](https://www.privacyrights.org/topics/13).

Note: I use a fake birthday when I register for sites that ask for it. I usually use the same fake birthday, so I can remember it when I need to. It's nice when all your friends know it is your birthday -- 🎂🎉🎂🎉 and all -- but consider what you're trading. 

## Set Up A Password Manager
I resisted this for a long (long) time because the idea of storing my passwords with a third party didn't sit right with me, but a series of conversations with some very smart privacy and digital security trainers convinced me that even centralized proprietary services (Okta, LastPass, 1Password) are better than using the same password over and over and keeping it on a sticky note under your keyboard.

I went with [KeePass, on Martin Shelton's advice](https://medium.com/@mshelton/keypass-for-beginners-dc8adfcdad54#.q6rytpija) because I'm willing to put up with some inconvenience if it means I have (a little more) confidence in the security of my key store.

## Encrypting Email

Sad truth: there are not good tools for encrypting email without dropping down to the command line. [Mailvelope](https://www.mailvelope.com/) is designed to work for webmail, but it can be super hard to use. Enigmail is a Thunderbird plugin but I found it, also, pretty hard to set up and manage. EFF's Surveillance Self Defense has some [resources on setting up Enigmail](https://ssd.eff.org/en/module/introduction-public-key-cryptography-and-pgp) though.

Other tools:
+ Proton Mail (with [notes on limitations](https://www.wired.com/2015/10/mr-robot-uses-protonmail-still-isnt-fully-secure/))
+ Mailpile
+ Tutanota (also a free encrypted mail service)

Recommended Reading: [Introduction to Public Key Cryptography](https://ssd.eff.org/en/module/introduction-public-key-cryptography-and-pgp) for a great introduction to what is happening under the hood or [Why Email Encryption Matters](https://level-up.cc/curriculum/safer-communication/pgp-gpg-email-encryption/input/why-email-encryption-matters/) for context on email. 

## Sharing Documents and Editing Collaboratively

Two factor authentication is great for keeping h@x0rz out of your Google Docs, but if your threat model includes subpoenas, you're dependent on Google's subpoena policy. And a related but distinct problem is that, while Dropbox is a superhandy way to make sure you have access to your files from as many computers as you use, storing unencrypted files on Dropbox is definitely perilous, from a privacy standpoint. 

Full disclosure: I have used Dropbox to coordinate two mortgage applications. Scanned every last bit of personal financial data and organized it into folders. I deleted those files recently, but I didn't [purge](https://www.dropbox.com/help/8423) them yet. Will do that.

I asked around about good answers to both questions (secure collaborative editing; secure storage between computers) and got the following suggestions, which I haven't yet looked closely at. Keeping these notes are edited some from the original but for the moment I'm just cutting and pasting...

> [Cryptpad](https://beta.cryptpad.fr/pad/) is an encrypted Etherpad clone. Their system encrypts documents in your browser before uploading them to the server. Your decryption key is incorporated into the URL, but not stored (it's tucked into the [fragment identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Locator) -- the portion of the URL after the # -- so the only way to decrypt the page is with the full URL. Their [privacy policy](https://beta.cryptpad.fr/privacy.html) is pretty good, but it is definitely conceivable that they could be hacked or otherwise compelled to add malicious code that would circumvent their own encryption by grabbing the fragment identifier. Still: it is one interesting option for collaborative document editing. 

> [CrypTag Notes](https://www.patreon.com/posts/7643700) is a shared note-taking app that is open source and uses end-to-end encryption.  Instead of a centralized server (most services, including Google Docs, Cryptpad, Signal use a centralized server), CrypTag Notes lets you decide how and where to store notes. So you can use it with a file-syncing service (like Dropbox), over [Sandstorm](https://apps.sandstorm.io/app/mkq3a9jyu6tqvzf7ayqwg620q95p438ajs02j0yx50w2aav4zra0) or on your own server. You can run it over Tor, which wouldn't protect the data in a file but would anonymize contributors. Big drawback: only one person can edit at a time. Big advantage: it's a desktop app, first. So you don't have to trust anyone with data storage, you just need good key hygiene. It's still rough around the edges, but it's very useful and usable in its current form.

[BoxCryptor](https://www.boxcryptor.com/en) seems like a very usable solution for encrypting files that you're storing on Dropbox. Not a collaboration tool, but great if you're using Dropbox as your default file server. It's proprietary, though, and though Lifehacker likes it, I haven't found any endorsements that impress me.

> [Cryptomator](https://cryptomator.org/) is free and open source and very similar to Boxcryptor. It could use some usability/UX help for sure, but it seems to work OK.



# Threat Modeling for Journalists

Threat modeling is a useful exercise if your primary concern is protecting your own privacy and integrity. But don't underestimate the value of solidarity in all this. Plus, people change and our threat models change. The more you can incorporate as basic hygiene, the easier it is to take stock when your landscape changes radically.  

Nonetheless, your current threat model is a good place to start to prioritize. 
[This is a good starting point](https://onlinejournalismblog.com/2014/07/17/three-examples-of-different-threat-models/)

Nutrition is a good analogy. You're almost always better off making gradual, lasting changes to your eating habits than going on a temporary diet that you'll drop once you reach your goal. And if you are allergic to peanuts and just got diagnosed with diabetes and you'd really like to lose weight (for the sake of your appearance) and you're interested in trying to eliminate meat from your diet (for the sake of your own morals), you probably want to start by adapting your diet to your potentially fatal allergy and your diabetes. And then you can slowly sort out portion control and snacking without raining havoc on your blood sugar. Eliminate meat while giving yourself permission to have a salad with chicken in it if the only vegetarian option is creamy mac and cheese. Eventually it will feel second nature, but at first? No way. 
