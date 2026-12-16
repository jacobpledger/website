---
title: Computer Security Best Practices
layout: note
category: Note
---


You can start simple for this: protect your most important accounts first (email, banks) and work from there. If you share passwords from other accounts to those important accounts, fix it.

1. Do NOT re-use passwords, this is a very easy way for people to get into multiple accounts if they get it once (called password stuffing[^1]. AFAIK banks will not cover you if this is what causes a breach in your account. THIS INCLUDES using the same password with a few characters different, still very easy to hack.
2. Passwords should be [long](#password-length), you can use [6+ word](#passphrase-length) pass-phrases and include some numbers and symbols as an extra measure (don’t use easy to guess info like birthdays, old addresses, pets, etc.) If you use a password manager it can create passwords or pass-phrases for you.
3. Enable [Multi-factor Authentication](#multi-factor-or-2-factor-authentication) (MFA/2FA) on your accounts
    * One time passcode MFA (rotating numbers) is better than email or text MFA
4. Protect your email account with MFA and a strong password, print or write down [recovery codes](#recovery-codes) and keep somewhere safe. Your email is the most important thing to secure this way, since it’s the gateway to all of your other accounts. (If they get your email, everything else can be gotten to via “forgot password”)
5. Use a password manager to help with keeping passwords and MFA codes. Apple passwords if you have an IPhone and/or Bitwarden (free) or 1Password (not free) are all good.
    1. If you use a password manager protect it with MFA and a strong password, download recovery codes and put them somewhere safe
6. Enable MFA on your Apple or Google account for the device you’re using. Set up a Recovery Contact. Print or write down your recovery code, put it somewhere safe.
7. A bit more technical, make sure your router password is not the default, use a strong password. Make sure your wifi password is strong. 

Here’s another good list to follow, I’m going to be following this for having important account info (insurance info, utilities info) and cash physically on hand 
https://www.cbc.ca/news/politics/cyberattack-checklist-canada-9.7462735


Some extra notes:

Update your router firmware

* Bitwarden’s MFA is NOT free, it’s $20/YEAR. Passwords, passkeys are free, and you can store the seeds for the MFA there for free in case you lose your other authenticator.

* You can use Authy for MFA for free

Explanatory Notes

[^1]: Password Stuffing
Hackers keep notes and pass around passwords they’ve seen before. They’ll try to “stuff” known passwords into login fields just in case you’ve reused one or are using a common one

## Password Length
Length is the most important factor in password strength. The math is simple. Each character in the password could be one of 26 lowercase letters, 26 uppercase characters, 10 digits, and ~36 symbols for a total of 108 possibilities. Each additional character multiplies that number of possibilities by itself, so the number of passwords to guess is [108x108…x108] for the length of the password, or 108length. Let’s pretend it takes 1 year to go through all possible passwords of 108length. If you add 1 character and instead do 108length+1 going through all possibilities now takes 108 years. If you can’t use symbols, you shave it down to 62length but the principle is the same. Each additional character geometrically increases the number of possibilities.

## Passphrase Length
Again, longer is better. The specific recommendation of 6+ words comes from here. This is part of the Diceware method of passphrase creation. These are the sort of things you might want to use for your important accounts that you want/need to remember the password for, such as your password manager.

## Multi-Factor or 2-Factor Authentication
The idea in theory is that you log in using 2 “factors” of different kinds, something you know (password) and something you have (a device key of some sort). The idea originally involved a little USB dongle that handled these codes, but it was inconvenient for most people and yet extremely necessary, so now we have apps for that. Some are still reluctant to keep their passwords and 2FA codes together in the same password manager as it violates the concept, but for most people the tradeoff of slightly reduced security is worth it, given the frequency of having to use them.
OTP (One-Time Passcodes): 6-digit codes that rotate every 30 seconds
OTP > Email > SMS
    * Ideally do NOT use SMS. It’s better than nothing but if someone really wants in there are ways around it

## Password Managers
People (correctly) clock password managers as being a single point of failure. The tradeoff is that:
1. you get unique, complex passwords for every site that you don’t have to memorize,
2. it can autofill for convenience
3. it will not autofill on the incorrect website, so lookalike scam websites wont get your credentials (unless you enter them yourself)
4. Most password managers now will also tell you if you’ve been involved in a breach, so you can take steps

Note: 1Password got breached recently, but they built their system and handled it correctly and the data remains encrypted. It’s theoretically possible to eventually decrypt the stolen data given enough computing oomph or research breakthroughs, so in cases like this you rotate your passwords anyway, but this gives you time without urgency to do so.

## Recovery Codes
Are for if you lose access to your 2FA/MFA authenticator, otherwise you wont be able to get back into your account. Print your important recovery codes and keep them with your important documents, the sort of stuff you’d want to save in an emergency. (I keep less important ones in a password manager)
