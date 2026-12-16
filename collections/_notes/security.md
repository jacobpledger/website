---
title: Computer Security Best Practices
layout: note
category: Note
---


You can start simple for this: protect your most important accounts first (email, banks) and work from there. If you share passwords from other accounts to those important accounts, fix it.

1. Do NOT re-use passwords, this is a very easy way for people to get into multiple accounts if they get it once (called password stuffing[^1]. <em>This includes using the same password with a few characters different</em>, still very easy to hack.
2. Passwords should be long[^2], you can use 6+ word[^3] pass-phrases and include some numbers and symbols as an extra measure (don’t use easy to guess info like birthdays, old addresses, pets, etc.) If you use a password manager[^5] it can create passwords or pass-phrases for you.
3. Enable Multi-factor Authentication[^4] (MFA/2FA) on your accounts
    * One time passcode MFA (rotating numbers) is better than email or text MFA
4. Protect your email account with MFA and a strong password, print or write down recovery codes[^6] and keep somewhere safe. Your email is the most important thing to secure this way, since it’s the gateway to all of your other accounts. (If they get your email, everything else can be gotten to via “forgot password”)
5. Use a password manager to help with keeping passwords and MFA codes. I'd suggest Apple Passwords if you have an iPhone, or [Bitwarden](https://bitwarden.com) or [1Password](https://1password.com).
    * If you use a password manager protect it with MFA and a strong password, download recovery codes and put them somewhere safe
6. Enable MFA on your Apple or Google account for the device you’re using. Set up a Recovery Contact. Print or write down your recovery code, put it somewhere safe.
7. Back up your files. This will help save you if all else fails. Just putting your files in the cloud is not a backup, even if marketing tells you so. Employ the 3-2-1 backup strategy: 3 copies of your data, on 2 separate media, 1 of which is somewhere else. I suggest a combination of Apple's Time Machine and [Backblaze](https://www.backblaze.com) if using a Mac. Important documents, recovery codes, and family photos are the main things you probably want to be thinking about here. You should also regularly test that you can restore your backups, but that's a more involved step.
8. Keep your devices up-to-date. Having them update automatically is best. Remember to do so for obscure devices like your router. Unfortunately some are more technically involved than others.
9. A bit more technical, make sure your router password is not the default, use a strong password. Make sure your wifi password is strong. 


Some extra notes:

Update your router firmware

* Bitwarden’s MFA is NOT free, it’s $20/YEAR. Passwords, passkeys are free, and you can store the seeds for the MFA there for free in case you lose your other authenticator.

* You can use Authy for MFA for free

Explanatory Notes

[^1]: Hackers keep notes and pass around passwords they’ve seen before. They’ll try to “stuff” known passwords into login fields just in case you’ve reused one or are using a common one

[^2]: Length is the most important factor in password strength. The math is simple. Each character in the password could be one of 26 lowercase letters, 26 uppercase characters, 10 digits, and ~36 symbols for a total of 108 possibilities. Each additional character multiplies that number of possibilities by itself, so the number of passwords to guess is 108x108…x108 for the length of the password, or 108<sup>length</sup>. Let’s pretend it takes 1 year to go through all possible passwords of 108<sup>length</sup>. If you add 1 character and instead do 108<sup>length+1</sup> going through all possibilities now takes 108 years. If you can’t use symbols, you shave it down to 62<sup>length</sup> but the principle is the same. Each additional character geometrically increases the number of possibilities. (Assuming a password composed of random characters from that set of 108).

[^3]: Again, longer is better. The specific recommendation of 6+ words comes from [here](https://theworld.com/%7Ereinhold/dicewarefaq.html#howlong). This is part of the [Diceware](https://theworld.com/~reinhold/diceware.html) method of passphrase creation. These are the sort of things you might want to use for your important accounts that you want/need to remember the password for, such as your password manager.

[^4]: The idea in theory is that you log in using 2 “factors” of different kinds, something you know (password) and something you have (a device key of some sort). The idea originally involved a little USB dongle that handled these codes, but it was inconvenient for most people and yet extremely necessary, so now we have apps for that. Some are still reluctant to keep their passwords and 2FA codes together in the same password manager as it violates the concept, but for most people the tradeoff of slightly reduced security is worth it, given the frequency of having to use them.
    OTP (One-Time Passcodes): 6-digit codes that rotate every 30 seconds  
    OTP > Email > SMS  
    Ideally do NOT use SMS. It’s better than nothing but if someone really wants in there are ways around it  

[^5]: People (correctly) clock password managers as being a single point of failure. The tradeoff is that:
    1. you get unique, complex passwords for every site that you don’t have to memorize,
    2. it can autofill for convenience
    3. it will not autofill on the incorrect website, so lookalike scam websites wont get your credentials (unless you enter them yourself)
    4. Most password managers now will also tell you if you’ve been involved in a breach, so you can take steps

    Note: 1Password got breached recently, but they built their system and handled it correctly and the data remains encrypted. It’s theoretically possible to eventually decrypt the stolen data given enough computing oomph or research breakthroughs, so in cases like this you rotate your passwords anyway, but this gives you time without urgency to do so.

[^6]: <b>Recovery Codes</b> are for if you lose access to your 2FA/MFA authenticator, otherwise you wont be able to get back into your account. Print your important recovery codes and keep them with your important documents, the sort of stuff you’d want to save in an emergency. (I keep less important ones in a password manager)
