**Update – September 2018:** The following instructions only work for version 1.1.2 of the app and below. The v1.4.1 update added [certificate pinning](https://docs.mitmproxy.org/stable/concepts-certificates/#certificate-pinning), which prevents mitmproxy from working. Manually install an old version of the app (.apk on Android, .ipa on iOS) to continue using this method.

---

The following method can be used to intercept your phone's traffic to grab your `iksm_session` cookie from the app.

### Obtaining your SplatNet cookie using mitmproxy

1. Download mitmproxy by following the instructions for your operating system [here](https://docs.mitmproxy.org/stable/overview-installation/). Releases for Mac, Windows, and Linux can be found [here](https://github.com/mitmproxy/mitmproxy/releases). If you're on macOS and have [Homebrew](http://docs.python-guide.org/en/latest/starting/install3/osx/) installed, you can run `brew install mitmproxy`.

2. Run `mitmweb` by clicking on the downloaded/installed file. You can also navigate to the folder and run `./mitmweb` from the command line.

3. Obtain your computer's internal IP address:  
(Mac) Go to System Preferences > Network > Wi-Fi > Advanced… > TCP/IP > IPv4 Address.  
(Windows) Run `ipconfig` from Command Prompt/PowerShell and look under "IPv4 Address."

4. (Android) Go to Settings > Wi-Fi > long press to modify network. Set Proxy to "Manual" under advanced options. For Proxy hostname, enter your computer's internal IP from before and enter the port as 8080.  
(iOS) Go to Settings > Wi-Fi > tap on network name or info icon. Chose "Manual" under HTTP proxy. For Server, enter your computer's internal IP from before and enter the port as 8080.

5. Go to [http://mitm.it/](http://mitm.it/) on your phone and download/install the certificate for your device (only needs to be done once). On iOS (10.3 and later), you'll also need to navigate to Settings > General > About > Certificate Trust Settings, and turn on trust under "Enable full trust for root certificates."  
For more information, see the [certificates page](https://docs.mitmproxy.org/stable/concepts-certificates/) on the mitmproxy docs website and scroll down to "Installing the mitmproxy CA certificate manually."

6. Open the Nintendo Switch Online app ([Android](https://play.google.com/store/apps/details?id=com.nintendo.znca&hl=en), [iOS](https://itunes.apple.com/us/app/nintendo-switch-online/id1234806557?mt=8)) on your phone, log in if you have not done so previously, and click on Splatoon 2 under Game-Specific Services.

7. In the mitmweb tab that opened before, look for the line that says `https://app.splatoon2.nintendo.net/?lang=en-US`. Grab the `cookie` value from the Request tab (in the format `iksm_session=xxxxx` where `xxxxx` is your cookie). Copy and paste this into the script when prompted. (Or, enter it manually by opening `config.txt` and entering `xxxxx` as the value for `cookie`.)

8. Return your phone Wi-Fi settings back to normal (i.e. set Proxy back to "None").

   The default format for `config.txt` file is provided below for reference:

   ```
   {
       "api_key": "",
       "cookie": "",
       "session_token": "",
       "user_lang": ""
   }
   ```
   where `api_key` is your stat.ink API key, `cookie` is your `iksm_session` cookie, `session_token` is your account token used to generate cookies (should be blank if user is manually acquiring cookies from the app), and `user_lang` is your [[locale|languages]].

   See the [[custom keys]] page for other optional keys that you may manually include.