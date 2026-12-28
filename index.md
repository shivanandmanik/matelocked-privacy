# MateLocked privacy policy

Last updated: 28 December 2026. Applies to version 0.7 and later.

MateLocked limits the apps and websites you choose, and lets friends you pick ("mates") approve extra time. It needs an account for this. It has no ads or analytics, and we never sell your data.

## What stays on your phone

With your agreement, MateLocked uses Android's accessibility service to see which app is on screen and to read the address bar in your browser. It uses this only to count time and to block the apps and websites you chose. It does not keep a history of the pages you visit.

MateLocked also reads the list of apps on your phone, so you can pick which to lock and so it can recognise browsers and apps that must not be locked. That list stays on your phone.

Your list of locks and the time used in the current day or hour are kept on your phone. We never receive them, except for the single lock in a request you send, described below.

If you turn on Usage access, MateLocked also reads your phone's own record of which apps were on screen and when, to show the Screen Time tab. If you agree, it also uses this record whenever blocking starts again after being off, for example because your phone stopped MateLocked, to count the time you spent in locked apps meanwhile. It keeps the time per app and per hour for up to five weeks, on your phone only. This is optional, and you can turn it off in Android settings. The record itself is never sent to us or your mates. Minutes counted from it become part of the time used on a lock, which a mate sees if you ask for extra time.

For the question "Is this important?", your phone remembers when each app with a time limit was last on screen. This also stays on your phone.

MateLocked counts the days on which blocking stayed on, to show your progress in the Mates tab. This stays on your phone unless you choose to show it to your mates.

## What our server keeps

- **Your account:** your Google account's ID and name, the username you choose, and when you joined. Google's sign-in message also contains your email address and profile picture link. We use that message only to check it's you, and don't store the email address or picture.
- **Your passcode:** your phone sends it to our server to be checked. We store it only in a scrambled form (a keyed hash), never the passcode itself, with the number of wrong tries, any waiting time and when it was last reset.
- **Your mates:** who your mates are, and whether you've ever had one.
- **Your requests:** who sent it, who it's for, the answer and the times. A request about a lock also contains the app or website, its limit and the change you want. A request for extra time adds how many minutes you've used in the current day or hour.
- **Your progress, only if you choose to show it to your mates:** how many days in a row you kept blocking on, how many of the last 7 days, and when your phone last sent this. Turning it off in Settings deletes both numbers from our server. Mates stop seeing them after 7 days if your phone sends nothing new.
- **Your phone's connection:** a sign-in key (scrambled), when you last signed in, and a Firebase installation ID, used to send notifications to your phone. Google's Firebase creates this ID when you first open the app, before you sign in.

We use this only to run MateLocked: to sign you in, connect you with your mates, and deliver requests and answers.

## Who can see it

- **Mates:** your name, your username, when you last reset your passcode, and the requests and answers you send them. They can see past requests until those are deleted, even after you stop being mates. If you choose to show it, they also see your progress: the two numbers above. They never see your other locks or other usage.
- **People you invite as mates:** your name and username. Someone who types your exact username can send you an invitation, but doesn't see your name unless you accept.
- **Companies that run parts of the service for us:** Cloudflare hosts our server and database. Google provides sign-in and notifications (Firebase Cloud Messaging). Like any internet service, they handle technical data such as your IP address. Notifications sent through Google contain no names, apps or websites.

We share data with nobody else, unless the law requires it.

## How long we keep it

- Requests are deleted about 30 days after they were sent.
- Everything else is kept until it is replaced or removed, for example when you stop being mates, or until you delete your account.
- Deleted data can remain in Cloudflare's database backups for up to 7 days.
- Google may keep the Firebase installation ID after you delete your account. We delete our copy, so we can no longer link it to you.

## Security

Data is encrypted while it travels between your phone and our server.

## Deleting your account and data

- **In the app:** Settings (the gear at the top) > Delete account.
- **Without the app:** [delete your account on the web](https://api.matelocked.workers.dev/delete-account).

Both delete your account, mates and requests from our server straight away. Your mates are told that you're no longer their mate. Uninstalling MateLocked deletes what is on your phone, but not your account.

## Children

MateLocked is for people aged 18 and over.

## Changes

If this policy changes, we'll update this page and the date at the top.

## Contact

shivanand.devapps@gmail.com
