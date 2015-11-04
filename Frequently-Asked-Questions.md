Some common questions people have asked us about Better Angels/Buoy and our answers to them.

* [Implementation choices](#implementation-choices)
* [Privacy concerns](#privacy-concerns)
* [Concerns about misuse](#concerns-about-misuse)

# Implementation choices

## Why did you make a WordPress plug-in?

Because relatively non-technical people with extremely limited financial resources can easily install, use, and deploy WordPress-based software in the real world. Further, most existing small organizations such as domestic violence shelters, legal aid service sites, and other community-run online centers already use WordPress to provide a web presence. And finally, because Web-based technology delivered to users on-demand is harder for an abuser to detect; since the app needs no installation onto a survivor's phone, there is no app for an abuser who is rifling through the installed apps on their phone to find. (See also [Privacy concerns](#privacy-concerns) for more details.)

### Won't scaling be a problem using WordPress?

Maybe, but remember that Buoy is intended to be a (somewhat) *decentralized* and *community-run* system. We believe Buoy will be more effective for the people who need it if a single Buoy instance does not need to support millions of users, but rather only several hundred or thousands at most. This is because, in a group of a million people, there are in fact many distinct "communities." Buoy's design philosophy is to more closely match real-world communities, which are understandably limited in size. We have no intention or desire to create a globalized (and globalizing) tool like Facebook, Twitter, or Google. Their architectures do not accurately reflect most people's social realities or needs.

# Privacy concerns

## If I use buoy, will other people be able to track my movements?

No. Buoy never records your location or movements without your explicit permission to do so. The only time Buoy knows where you are is when you press the emergency alert button. Buoy then sends this information only to the people you added to your emergency response team. Your last known location is stored for a maximum of 2 days before being automatically deleted. Buoy immediately ceases transmitting your location the moment you close it.

## Can people I didn't invite see my notifications?

The short answer: No. The emergency alerts Buoy sends are cryptographic hashes (long strings of letters and numbers), not location details or readable messages. When someone on your response team receives an alert, they must first authenticate to the Buoy server before receiving any information about the alert other than the fact that you were its sender.

The longer answer: Unfortunately, Buoy is likely *not secure* against State-level adversaries such as federal government agencies or massive multi-national corporations. However, Buoy is designed to be secure against less sophisticated adversaries, particularly malicious individuals. This includes individuals with superior technical abilities such as police officers or technically-savvy intimate partners.

Buoy's ultimate privacy guarantees depend in part on the security capabilities of the organization(s) who install the Buoy software. Since Buoy is free software and can be installed and administered in a wide variety of environments, we cannot make any claims as to the security or privacy of a specific Buoy server instance.

That said, Buoy closely follows the [National Network to End Domestic Violence's technological safety guides](http://techsafety.org/) and implements many recognized best practices to ensure user safety and privacy. We also encourage you to follow the directions in the [Buoy Walkthrough](https://github.com/meitar/better-angels/wiki/Buoy-Walkthrough) and our [Security advice](https://github.com/meitar/better-angels/wiki/Security-advice), along with any on-screen instructions while using Buoy to ensure you have the best and safest experience.

## If my abuser has access to my phone will they know I use Buoy?

Buoy's design intentionally makes it difficult for people to know that you even have a Buoy account. However, no software can totally protect you from someone who has physical access to your phone and the knowledge of how to conduct forensic analysis on its contents. That said, there are numerous steps you can take to hide your use of Buoy from people who have physical access to your phone.

Buoy is unique among crisis response tools of its kind because it does not require installation on your phone. While you *can* create a shortcut to your Buoy panic button screen on your home screen if you want, the same screen is always accessible to you simply by knowing its web address (URL). If you have reason to believe that someone you don't trust has physical access to your phone (and/or your phone's home screen is not protected by a strong passphrase), then we recommend not "installing" the shortcut to Buoy's panic buttons on your phone and instead memorizing the address of your Buoy provider's website. You can access this address using the web browser of *any* device, such as a friend's phone or a public computer at a library; you are not limited to using Buoy with the device on which you created an account.

For even more thorough privacy tips, please see our [Security advice](https://github.com/meitar/better-angels/wiki/Security-advice) page.

# Concerns about misuse

## Will I start getting spam notifications if I use Buoy?

No. Buoy works by enabling you to define who you trust, but not how to contact them. The people you trust must then tell Buoy how best to reach them in case of an emergency. In order for an alert to be sent, you must first invite a specific person to join your response team *and* they must confirm this invitation. We call this process "mutual-verification" because it means only the people you want to notify and who have also opted-in to receive emergency notifications from you will actually receive any messages you send.

Additionally, you can tell Buoy to stop sending notifications to specific people (or to re-start sending specific people notifications) at any time even without removing them from your response team.