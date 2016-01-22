> [Wiki](Home) ▸ [[Projects]] ▸ [[Buoy]] ▸ **Security advice**

This guide describes how to use Buoy in the safest and most secure way possible. While you don't have to follow most (or even any) recommendations in this guide for Buoy to work, the more of these guidelines you are able to follow the safer you will be whenever you use Buoy. Most of these guidelines can also be applied to other apps or websites, too, although this guide is specific to Better Angels' Buoy.

# Protecting access to your user account

When a service provider installs the Buoy software on their server, the software checks for the presence of additional security tools and warns the person performing the installation if those are missing. These additional security tools include plugins like [Google Authenticator](https://wordpress.org/plugins/google-authenticator/) and, when one becomes available, an [SQRL](https://www.grc.com/sqrl/sqrl.htm) plugin, that enable you to add additional protections against unauthorized access to your Buoy account so that it is more difficult for other people to impersonate you.

If these extra security tools are not available on your Buoy installation, consider prodding your service provider into adding them so that you and everyone else who uses their Buoy instance can benefit from them. We only ever recommend free software.

## Protect your Buoy account with 2-factor authentication

Two-factor authentication is a mechanism that adds an additional password to your account on top of your existing username and password combination. This second password, however, is randomly generated each time you want to log in. Buoy admins can install one of [many WordPress plugins to enable two-factor authentication with Buoy](https://codex.wordpress.org/Two_Step_Authentication#Plugins_for_Two-Step_Authentication).

TK-complete me!

# Documenting evidence of a crisis situation

We recommend using [CameraV](https://guardianproject.info/apps/camerav/) for gathering evidence of abuse, including for taking photographs of injuries sustained after a violent incident and for photographing abuses such as police brutality as they occur. CameraV is a free software project [available as an Android app](https://play.google.com/store/apps/details?id=org.witness.informacam.app).

# Advice for Buoy administrators

## Protect against eavesdropping by using a free HTTPS/TLS certificate from LetsEncrypt.org

## Protect against leaks from email notifications

TK-TODO

Use the [WP PGP Encrypted Emails](https://wordpress.org/plugins/wp-pgp-encrypted-emails/) plugin.