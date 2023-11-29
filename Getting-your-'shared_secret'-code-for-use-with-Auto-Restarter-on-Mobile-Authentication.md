### IdleSteam.com shared_secret tutorial

Written and compiled by: [Ti Rone - Owner of IdleSteam](https://steamcommunity.com/id/tirone)

(SteamTimeIdler.com has been renamed to IdleSteam.com)


--------------------

Much more detailed instructions for IdleSteam.com customers available at:

https://IdleSteam.com/shared_secret

--------------------

# THIS METHOD NOW ONLY WORKS WITH DESKTOP AUTHENTICATION -> [#](#getting-shared-secret-from-steam-desktop-authenticator-windows)
1. Go to: https://github.com/Jessecar96/SteamDesktopAuthenticator and scroll down to 'detailed setup instructions'. Follow that through.
2. Once downloaded, installed and setup scroll down to "[Getting Shared Secret from Steam Desktop Authenticator (Windows)](#getting-shared-secret-from-steam-desktop-authenticator-windows)"

--------------------

**IMPORTANT:** DO NOT SHARE YOUR shared_secret CODE. There are fake idling sites that ask for your shared_secret and then steal your items/account. These websites have no relation to [stidler.com (IdleSteam)](https://IdleSteam.com). Please be VERY cautious when managing your shared_secret code.

**Note 1:** This page is intended for [stidler.com (IdleSteam)](https://IdleSteam.com) users

**Note 2:** This is not needed if you are using Email Authentication. [UPDATE ALERT: Do not use email authentication as it is extremely insecure and unreliable for use with AutoRestarter.)

**Note 3:** Once you get your shared_secret you will never need to enter your mobile auth code again, our servers will generate your auth code automatically even if you want to manually start your idles! We even offer a special feature to have your Auth codes generate on stidler.com itself

**Note 4:** If you are really struggling to find it in the encrypted file you can leave a comment on [stidler.com Owner's profile on Steam (me)](http://steamcommunity.com/id/tirone/) and I will add you and pick it out for you or you can [Request a Steam Add](https://IdleSteam.com/support/request-a-steam-friend-invite/). (I recommend you hide parts of the code so you don't have an image hosted publicly. It can be used to generate Authentication codes.


Contents:
* [Getting Shared Secret from Android (Windows)](#getting-shared-secret-from-android-windows)
* [Getting Shared Secret from iOS (Windows)](#getting-shared-secret-from-ios-windows)
* [Getting Shared Secret from Steam Desktop Authenticator (Windows)](#getting-shared-secret-from-steam-desktop-authenticator-windows)


---------------------
---------------------
---------------------
***





# Getting Shared Secret from Android (Windows)

When you install the Steam Mobile App on an Android device, you are required to use it to generate your SteamGuard codes. For us to automate this with AutoRestarter without using your phone every time, you need to get the Shared Secret from your phone.

You can only do this with a rooted Android. (Valve recently patched the un-rooted method):

---

If you have a rooted android phone, you can simply browse to the files you need using Root Explorer and copy the file you need and get it to your desktop using Dropbox or similar.

The file you will need is:

`/data/data/com.valvesoftware.android.steam.community/f/Steamguard-STEAMID64`

If you don't have a rooted phone, you will not be able to access the /data folder, even if you install Root Explorer.

##### Inside of the file you will find the code.

If you are unsure how to get the code, then add: https://steamcommunity.com/id/tirone/ or [request a steam add](https://IdleSteam.com/support/request-a-steam-friend-invite/) to have it picked out for you :)

---

# Getting Shared Secret from iOS (Windows)

Note: If you have issues with ios check this page out: https://forums.backpack.tf/topic/45995-guide-how-to-get-your-shared-secret-from-ios-device-steam-mobile/


When you install the Steam Mobile App on an iPhone, you are required to use it to generate your SteamGuard codes. For us to automate this with AutoRestarter without using your phone every time, you need to get the Shared Secret from your phone.

To get your shared secret from your iOS device, you will first need to make a backup of your device in iTunes. (NOTE: iTunes should be downloaded through the Apple website and not over the Windows store.)

To browse your backup, you need to install iExplorer.

https://macroplant.com/iexplorer

Install and run iExplorer. Hit to use demo mode, and then at the bottom hit to browse backups.

At the top right, you can type Steam in the search to make things faster.

You want to find the folder:

`AppDomain-com.valvesoftware.Steam`

Then browse to:

`\Documents\Steamguard-STEAMID64`

This is the file you want. Right click it and click **"View in Explorer"** NOT "Export to Folder".

Now open the file with Notepad++. The format is a little weird - your shared_secret is inside. If you are unsure how to get the code, then add: https://steamcommunity.com/id/tirone/ or [request a steam add](https://IdleSteam.com/support/request-a-steam-friend-invite/) to have it picked out for you :)

NOTE 1: There may be weird characters in the text file and it may look all strange, but you've probably got the right file. It's just extracting the correct bit of text

NOTE 2: The Generated Auth Code on IdleSteam should match the auth code on your phone. That's how you know if it's worked or not!

# Getting Shared Secret from Steam Desktop Authenticator (Windows)

If you can't do the above options there's always Steam Desktop Authenticator:
https://github.com/Jessecar96/SteamDesktopAuthenticator (Scroll down to 'detailed setup instructions' and follow the bullet points)

Once installed and setup, to get the shared_secret, open your SteamDesktopAuth folder and open 'maFiles'

Open the file with your steamID in Notepad and your code will be inside.

##### Inside of the file you will find a few entries you will need:

`"shared_secret":"#############################",`

NOTE: The Generated Auth Code on IdleSteam should match the auth code on your desktop app. That's how you know if it's worked or not!

If you are unsure how to get the code, then add: https://steamcommunity.com/id/tirone/ or [request a steam add](https://IdleSteam.com/support/request-a-steam-friend-invite/) to have it picked out for you :)

---

![Shared_secret](https://i.gyazo.com/45cecae6f515d8bdc0ff7fd1f624f464.png)

----------------------------------------------------------------

## Continue receiving 2factor codes on your phone

If you want to continue receiving your 2factor authentication code on your phone then simply navigate to idlesteam.com on your mobile browser and open your AutoRestarter popup window. If you still want to receive codes via an authentication app you can use:

1. [2FAS](https://2fas.com/) - [How to add Steam Guard to 2FAS](https://2fas.com/support/2fas-mobile-app/how-to-add-a-steam-guard-token/)
2. [Aegis](https://github.com/beemdevelopment/Aegis) - [How to add Steam Guard to Aegis](https://github.com/beemdevelopment/Aegis/issues/390)

