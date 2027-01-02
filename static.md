Static analysis is a technique used to evaluate the security of an application by examining its source code without executing it.  
Benefits -- early detection, complete coverage - app code not just the features  

## Types of Vulnerabilities that Static Analysis can detect  
Insecure storage - data stored in locations other apps or users can access  
Hard-coded sensitive information -- such as passwords api keys  
Insecure communication -- use of HTTP  
Insufficient cryptography -- Use of tls1.0 weak cyphers  
Insecure permissions -- requesting more perms than necessary giving app access to sensitive data  

**APK Sources**  
Google play store, Manufacturers play stores -- samsung galaxy store, amazon appstore, vivo app store etc  

## APK extraction  
To install from sd card or unknown source -- enable  Settings -> Security -> Unknown sources  
APK download from Third party app stores  -- https://apkcombo.com  
Extraction using third-party tools --  APK Export  - install this to export any app apk file  
Extracting The APK From The Device -- /data/app/com.example.myapp-1/base.apk  
Access to the /data/app/ directory is restricted for non-rooted users, which makes it difficult to explore or guess full package paths.  
If package name is known get the path --  adb shell pm path com.example.myapp  
if package name is not known try adb shell pm list packages | grep myapp  // to list package name first  
Once path confirmed download the apk -- adb pull /data/app/com.example.myapp-1/base.apk .  

## Disassembling the APK   
<img width="1034" height="618" alt="image" src="https://github.com/user-attachments/assets/a7e1eb02-75bd-4589-be27-983ff15da757" />

analyze the content of an APK file by using tools to decompile the app's source code to a more human-readable language,  
then decode the assets and resources to read any configuration files.  
APKTool allows us to decode the APK's resources, also supports rebuilding the APK after changes have been made.  
apktool d myapp.apk  //disassemble the apk with dir of same name in current dir with decooded files  
why apk why not open with 7zip ? because example - manifest file is encoded in APKs and cannot be read by simply unzipping the APK  

## Understanding the Manifest  
mousepad myapp/AndroidManifest.xml  
**Package Name** -- package="com.example.myapp" -- uniquely identifies the application  
also reveals target SDK version, different Android SDK versions may present different security implications.  

**Permissions** -- app request users to allow specif perms those declared here, poor security hygiene may request more permissions than necessary  
<uses-permission android:name="android.permission.INTERNET"/>  -- many others related to camera, storage, location, sms, contacts etc google  

**Application Class**  -- has many declarations one of the important ones are  
android:name="com.example.myapp.Init" means the Init class will run immediately when the app starts and before the main activity or user interacts.  
Developers usually use this for initializations but if vulnerable 3rd party is loaded 1st then a finding.  
Network Security config - is another one -- android:networkSecurityConfig="@xml/network_security_config  
specify custom trusted Certificate Authorities, permit or deny cleartext (HTTP) traffic, and other network-related settings  
vim myapp/res/xml/network_security_config.xml  -- shows the custom cert in use  
if cert pinning in place defined in this file as -- <pin digest="SHA-256">7HIpactkIAq2Y49orFOOQKurWxmmSFZhBCoQYcRhJ3Y=</pin>  
cert pinning is to ensure app talks to legit app server, ensures integrity of comms. need to modify this to use burp for interception add its cert  
ls -l myapp/res/raw  //network config file points to where cert is located  

**Components**  -- shows the activities of the application.  
<activity android:exported="true" android:name="com.example.myapp.MainActivity">  -- name of activity  
exported=true  activity is accessible from outside the app - can be launched from adb  
<action android:name="android.intent.action.MAIN"/> -- indicates main entry point of the application, the first screen launched when the user taps the app icon  

Followed by content providers and a service and use of Deep links(which are declared as activity with intent filters)  

**Application resources**  
The directory res contains resources like the app's layout, UI strings, images, and other static files - network setting  
notice the directory values within the res directory. This directory contains XML files with hardcoded strings and integers,  
such as Strings.xml, which stores UI strings as key-value pairs -- check for any sensitive creds, keys etc  
Also examine under res layout, drawabale, xml sub directories  

## Understanding Smali  
When an Android application is compiled, the Java compiler (javac) compiles .java files into Java bytecode (.class files).  
Likewise, Kotlin source files are compiled into .class files by the Kotlin compiler (kotlinc).  
These are then translated into Dalvik bytecode, and the output is bundled into .dex (Dalvik Executable) files.  
then packaged into apk with compiled code, resources, and manifest  
in APKtool baksmali is used to disassemble the Dalvik bytecode into a human-readable format known as Smali.  
Smali is a low-level, assembly-like language used by the Dalvik Virtual Machine and Android Runtime  

To be continued switching to Dynamic analysis  


## TCM Security  
Injured android - not there anymore on playstore  
install your app to test from playstore.  
pm list packages | grep injured  //find the apk path of the installed app / pm package manager.  
adb pull /datapp/~~/path/base.apk Injuredapppulled.apk   //pull an apk from installed, use this apk to run on rooted non playstore machine.  

Insecure apps for testing from owasp - https://mas.owasp.org/MASTG/apps/android/MASTG-APP-0001/  

**Android Manifest.xml**  
Is where the basics of the applications are defined such as minSDKversion, Permissions, activities, content providers.  
Permissions - what the app needs access to -- contacts, camera, internet, bluetooth etc.  
list of all permissions is listed in the developer.android.com. with descriptions  
Activities - basically UI elements/different screens in the app - example accounts, profile page etc.  
All activities must be defined in manifest along with whether exported=true or false to allow other apps to launch/not.  
Intent filter -- 2 types implicit and explicit intents.  
Explicit intents - Inside activities, to connect pages with data ex: whatsapp homepage to chat with specific user.  
implicit intents -  opening whatsapp say from chrome webpage - So whatspp should define this implicit filter in manifest. 
Only 1 explicit intent in manifest pointing to main page, rest all implicit intents.  
android:exported="true" is required on Android 12 and higher so external apps like Chrome are allowed to launch that WhatsApp Activity.  
Activities can also be exposed outside of the application -- setting exported=true in the activity. shouldn;t allow to get say profile from login page.  
You define these intents, activities, deeplinks etc in AndroidManifest.xml so the Android OS knows what your app can do before your app is ever launched or running in memory.  
Because Android manages battery and RAM strictly, **most installed apps are completely shut down in the background** Android cannot run your Kotlin/Java code to ask,  
"Hey WhatsApp, can you handle shared links?" Instead, Android reads your app's static AndroidManifest.xml file at installation time.  

Also for security and sandboxing --  
By default, one app cannot open another app's screens. Declaring an <intent-filter> (paired with android:exported="true") acts as an explicit security permission slip telling Android, "It is safe for external apps to launch this specific Activity, and only for these specific data types.  
Deep links say whatsapp and chrome - chrome defines deep links to catch all https, while whatsapp if opening from chrome is limited to  
Why link in chrome opens whatsapp when both has same deep links catchers ? exact host match has higher preference and another reason of 
deep links are part of activity, cannot be freely floating, androind should know which screen to open when link is clicked.  

Content providers - serve data from app to other, example contacts app shares contacts with whatsapp.  
if exported true can expose data to any user or app on the device.  
but exported should be true for other apps to access even with contacts permission.  
with androind.readpermission explicitly given to whatsapp to read contacts.  
on phone settings its simply allow access to contacts but in the code developer must declare read vs write.  

4 core components androidmanifest.xml. 
Activity, Service(for background service - message sync,), Broadcast receiver, content provider. 
Broadcast receiver -- whatsapp otp auto fill after google sms retriver sends broadcast. 
Service -- play a voice note in whatsapp chat and open gmai audio continues in background with a notification its running.  

Singning -- v1 is bad and has some issues - can be repacked with malicious content.  
V2 and V3 is the latest, apk signture shows google but sha2 is different for each app. 
app on google playstore are signed by google play  
developer simply logins to play console, uploads their android app bundle soda.aab signed with upload key.(signed with private and uploaded is public key).  
when user tries to install app from playstore, google play generates the apk and signs it with dedicated app signing key stored in googles hsm.  

The app is installed in /system which is not accessible from folder explorer without rooting.  
The app stores its runtime data such as images, chat backup etc on Android/data/package_name folder.  
ok whatapp stores chats in /data/data/com.whatsapp --requires root,  while local backups and media files on Android/med or Android/data - no root required.  

whatsapp does encrypt whatsapp chat backups, if someone steals it they cannot decrypt without key stored in /data/data which requires root access.  
Android/data - hides media from gallery.  
/Android/Media/com.whatsapp  -- allows gallery to index photos.  

Note: Unlike traditional desktop operating systems where the user control when a program opens and closes,  
Android completely controls the apps lifecycle - pausing, stopping or terminating processes to manage limited mobile power and memory resources.  
Desktop apps run as a continous single entry process main(), While android apps broken into independent components(activities,services) that android can destroy and recreate individually.  
Desktop apps stays in memory until closed, Android app must constantly saves its UI state because Android can kill it mid-use. 
Android kills older background processes to free memory for active apps, swiping away or leaving an app puts it in a cached background
Android acts as a central manager of the phone it needs a complete  
Because the android  acts as the central manager of phone it needs a complete blueprint of every app and AndroidManifest.xml serves as that blueprint.  
Why Manifest ? no single entry point, check what permissions app requires defined, minSDK defined.  
Right before app goes into background, app to save its instance state in the memoryRAM protected system process  
Activity record -- whenver you open a new screen activity record is created in memory holds the name of the screen, the intent that launche it and its position. 
Attached to this record is the bundle of UI data example typed text or scroll position 

• App Open: Activity (displays buttons) \(\leftrightarrow \) Service (plays music + updates notification).  
• App Closed: Activity is gone. Notification (displays mini buttons) \(\leftrightarrow \) Service (still playing music).  
So for music app services form majority, for banking app activity as everything requires user interaction.  
No, a Service does not have a user interface (UI) A Foreground Service must display a notification in the status bar (like a music player controller or a file download progress bar).  
However, the Android System UI draws that notification—the Service just sends text and icons to the system.  

## Manual Static analysis.    
apktool d test.apk     //decompile with apktool can use jadxui.  
Check the AndroidManifest.xml and other files for secrets, exported activities, backup, strings.  

**How to find hardcoded strings**.  
often found in resources/strings.xml. 
can also be found in activity source code.  
Threat vectors: login bypass if creds leaked,urls exposed, api keys exposed, firebase urls firebase.io.  

Resources->Res-Values->strings.xml and xmls.xml --- reveals aws keys and flags.  
Jadx text search - search through all of source code - search for http://, aws, password, key, firebase.io, sql etc.  
search both- code search results differs from values in strings resources  

**Flag1 to 4 of injured android static analysis**.  
In the source code - b3nac.injurendroid - is the main one to look for.  
Exported activities can be accessed anywhere from the phone.  
adb shell -- am start b3nacinjuredadnroid./b25lActivity.  
flag3 - strings.  
flag4 -- flag4 activity search for the string in code search and decode the base64.  
Jadx do renames the classes during decompilation and those are reflected in the decompiled code.  

**Enumerating AWS Storage buckets via static analysis.**  
aws id and secret in the strings.xml.  
cloud_enum. - doesnt work s3 could be deleted.  
use awscli to access the bucket with creds exposed in strings.xml.  

**Enumerating firebase databases via Static analysis.**  
json trick with firebase url.  
https://injuredandroid.firebase.com in flag8activity.  
firebase enum github - install  
python firebaseEnum.py -k injuredandroid.  //we also have an url so can use that k is the keyword  
https://injuredandroid.firebaseio.com/.json.  -- denied.  
https://injuredandroid.firebaseio.com/flags/.json.  -- flags dir name found in the source code of flag8activity encoded.  

**Automated analysis using Mobsf.**  
static analysis, hardcoded secrets and more..install run it.  
docker pull opensecurity/mobile-security-framework-mobsf:latest  
docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf:latest  
Default username and password: mobsf/mobsf  

# Android Dynamic analysis.  
**Introduction to SSL Pinning**  
SSL pinning - hardcoding public cert/public key hash of backend web server to prevent mitm interception  
key pinning is recommended if cert pinned if cert expired then app stops comms with backend. with key if expired can continue to use same cert just extend expiry  
Why SSL pinning - user downloads fake app that installs malicious root cert on device, attacker can silently capture bank app creds, 
ok why not ssl pinning for laptops ? 
- workplace security such as firewalls and proxies can't enforce policies
- tried and failed HPKP locked users out of website for months.
- on phone no browser inspect to view apps traffic requests, ssl pinning helps keep this private.
- Phones are more susceptible, example : govt spying by pushing mal root cert in public wifis unpinned apps handed over creds to attacker.
- Chromes or other browser app have an exception of pinning for its own domains say static.google.com  
Tools: Burp, proxyman(mac only), mitmproxy, charles proxy, fiddler etc.  

**How to bypass**
- check if pinning is in place Mobsf->Network security--> Pin set or not Or check res/xml/network_security_config.xml
  
**Dynamic analysis with Mobsf**  
https://mobsf.github.io/docs/#/dynamic_analyzer_docker  
requires root and access to /system which is denied in latest API 30+ - additional steps or a device is good  
Mobsf-->Start dynamic analysis  
try both older app and newer versions - helps if any exported activities with flags/sensitive info- nothing much  
configure burp on mobsf to capture requests for analysis  

<details>
<summary><h2>Intercepting Network traffic and SSL Pinning bypass</h2></summary>

**Burp setup and bypass ssl pinning**  
install burp, copy burp ca into the phone drag drop install cert(Convert .der to .pem for android compatibility and push it into device adb push ./burp.pem. and move it to /system/etc/security/cacerts/     
configure phone proxy to burp and open browser on device to see if traffic hits burp  
If NO ssl pinning - the target app should work fine though burp and traffic should appear proxy logs  
If SSL Pinning the app should crash  
<img width="563" height="218" alt="image" src="https://github.com/user-attachments/assets/f72f8096-2b3f-4d19-9b09-fd1df3e0895d" />

**Proxyman usage**  
Better because one click solution to install certificate on the device  
it auto detects the device, click override avd proxy and configure proxy on device   
since we have burp prof- better to ignore this and go with burp  

**Patching applications using Objection**  
Frida.re/docs/android  
learnfrida.info  
github.com/sensepost/objection  - runtime mobile exploration powered by Frida helps assess without jailbreak  

pip3 install frida-tools  //install first then objection frida --version  
pip3 install objection  

objection patchapk --source injuredAndroid.apk  //Need to have the AVD emulator running  
Creates a new apl file //drag drop this into the emulator for install  - if cert signing errors try manual patching   

**Patching with Frida and its scripts**  
https://github.com/JoanMengibarPrats/Android-SSL-Pinning-Bypass-Guide  
https://codeshare.frida.re/browse  
run one of the scripts after running the frida server  
frida-ps -Ua  //list runnng apps with process id  
frida --codeshare akabe1/frida-multiple-unpinning -U -p PROCESSIDOFAPP

**Patching applications manually** - manual could break if signing detection in place   
apktool d -r InjuredAndroid.apk  // d not decompile resources  
InjuredAndroid->Lib->x86_64->  //check app cpu architecture  
Check the API architecture of the emulator device  //on emulator device list  
Download the Frida gadget from github for the device cpu version  
https://github.com/frida/frida/releases/download/15.1.1/frida-gadget-15.1.1-android-x86_64.so.xz  
Copy the .so file into the x86_64 folder before copying rename it to libfrida-gadget.so  
Add reference to frida-gadget to SMALI code, in a known exported activity or otherwise accessible Activity (usually MainActivity.smali, or OnboardingActivity.smali):  
add this best to main activity, constructor before return void  
const-string v0, "frida-gadget"  
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V  
Recompile the app - apktool b <target.apk> -o <output_file.apk> (in this case target.apk points to the folder you decompiled in step #1)  
Sign with your key, and zipalign the app  

On newer versions of the Android OS, jarsigner is no longer the recommended method for signing an APK. I recommend using apksigner to sign the APK. The process is as follows (and can be found in this github post on apksigner usage https://stackoverflow.com/questions/10930331/how-to-sign-an-already-compiled-apk, the 2nd answer).  

How to sign application using apksigner:  

Step 1: Generate keystore  
keytool -genkey -v -keystore my.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias app  
Step 2: Zipalign the APK (The APK must be zipaligned before signing as outlined in https://developer.android.com/tools/apksigner  
zipalign -p 4 my.apk my-aligned.apk  
Step 3: Sign the application  
apksigner sign --ks-key-alias app --ks my.keystore my-aligned.apk  
Step 4: Verify the application  
apksigner verify my-aligned.apk  

Good Article on Android App Patching Process: https://koz.io/using-frida-on-android-without-root/  
Frida Gadget Documentation: https://frida.re/docs/gadget/ & Frida Releases: https://github.com/frida/frida/releases  

Install the signed app to the device  
Start the app- blank screen good - the injected libfrida-gadget.so library has opened a tcp socket waits for connection from frida  
objection explore  //pics the device and app  
android sslpinning disable  //disable ssl pinning  

**Dynamic analysis - Final notes and vectors**  
objection explore  //connects app to frida socket and resumes from blank screen  
android   clipboard  //monitor clipboard  
android memory dump all  
android sqlite connect test.db  
android ? lot of options  

Check if firebase creds stored on device storage after install  
Check logcat logs and start browsing app to see if anything sensitive in logs  
browse sdcard and storage for sensitive data  

Additional tool: https://sqlitebrowser.org/ DB Brower for SQLite.  

**Frida Codeshare**  https://codeshare.frida.re  
singele script for sslbypass, jailbreak detection evasion etc  
Download the universal ssl bypass and save it as .js  
Can also try objection explore -s "android root disable"  /to evade root detection  
objection explore --startup-script sslpinuniverbypass.js  

**Common issues - Cant decode resources**  
invalid resource directory name -- common error when dealing with kotlin application  
Kotlin uses app version 2  
objection patchapk -s blah.apk --use-aapt2  //this fixes it  
</Details>

**OWASP MASTG**
download the owasp mastg checklist for android from https://mas.owasp.org/MASTG/tests/#android and map it to specific masvs and maswe in additional columns of excel or csv  
this returns well organized checklist plus MASWE and MASTG referencs.  
MASTG - mobile app secu testing guide - checklist methodology  
MASVS - verification standard - standard security benchmark for each category such as storage, crypto etc  
MASWE - weakness enumeration - lists the potential weaknesses deviating from standard etc, actual vuln  
MASTG has more rows than MASWE because the same vuln class multiple places checked.  
MASTG - is mainly android app client side focused no server side checks for which owasp was should be referered  

**Exploiting exported activities**  
android:exported="true" in the android manifest.xml file with an intent filter  
Example attack: sensitive account activity is exported, malicious app can access it without auth/creds  
If an app targets Android 12 OR SDK>=31 or higher and defines an <intent-filter> without specifying android:exported="true" or android:exported="false", the app will fail to compile and the Android OS will block its installation.  
Prior to <=30 or <=Android11 -- activity with intent filters are by default exposed  - accidental exposure  

adb shell am start ActivityName, just put / before the last org.chromium.webview_shell/.WebViewBrowserActivity  
can also pass action and category values defined in intent filter to check if the results differ.  

**Exploiting exported services**  
just search for service in the manifest and see if exported.  
example, say a backup service is exported, attacker can run backup service which accepts path and action, attacker can run it to export backup to shared folder and read contents  
Or the service that allows invoice downloads  
adb shell am startservice -n com.victim.app/.services.AccountMaintenanceService --es "ACTION" "BACKUP_DB" --es "DEST_PATH" "/sdcard/Download/stolen_db.sqlite"  

**Exploiting exported broadcast receivers**  
example attack - the developer blindly trusts the incoming broadcast Intent to change the users email  
search for receiver check if exported and Notice there is no android:permission="..." restricting who can send this broadcast.  
tricky, the receivers need not be in manifest, can be inside exported activities source code as custom receviers defined in intentfilters example: registerReceiver(customReceiver, newIntentFilter("com.insecureahop.CUSTOM_INTENT")); - here com.insecuresho.CUSTOM_INTENT is the custom receiver name.  

adb shell am start com.insecureshop/.AboutUsActivity  
adb shell am broadcast -a com.insecureshop.CUSTOM_INTENT --es web_url "http://soda.com"  

If directly exported in manifest then below should work.  
adb shell am broadcast -a com.victim.app.ACTION_UPDATE_EMAIL -n com.victim.app/.receivers.AdminCommandReceiver --es "NEW_EMAIL" "attacker@evil.com"  

**Exploiting Android Deep Links**  
are less secure compared to app links.  
special type of links that can be handled by an app defined as wa://profile/1234 when shared over sms, clicking it will open whatsapp profile or something like that  
Starting API31 or Android 12, deep links are tied to a specific domain  
Attacks: arbitrary URL opening in Webview, Insecure parameter handling to XSS/RCE/XSRF/Path traversal  
Can use owasp scripts to list deep links and app links  
Search for android:scheme  - usually under an activity - then check the source code for what parameter it expects  
adb shell am start -W "insecureshop://com.insecureshop/web?url=google.com"  

**Exploiting Android Data Storage**  
r/w in external or internal storage, sensitive data in logs/notifications/clipboard/internal storage  
Available storages  
App specific storage - files removed on uninstall, files meant for your apps use only, other apps cant access, can be /data or dedicated folder on external storage uses methods such as geFilesDir(), getCacheDir(), getExternalFilesDir or getExternalCacheDir methods  
Shared storage - files intended to be shared with other apps, uses mediastore API method, permissions required to read external storage
Preferences - key value pairs.  
Databases -- structured data - can use sqlite browser to browse the local sqlite if any used by the app   
Things to check, check whats stored in private, shared and other places before after and during app usage  

**Exploiting SQL injections**  
search for content providers  database references and bad coding practices in the source code  
can be an injection on the local sqlite stored in private storage or the backend server sql  

**OWASP demos for Android 96 demos available - solve these for understanding using a vulnerable apps provided by owasp**  
not necessary to find whats found in demos, just to follow the steps and get used to it..  

<details>
  <summary><h2>AndroGoat Findings</h2></summary>

  Start Android visual studio->start the device as root google api no playstore  
  adb root, adb shel whoami //connect to device shell as root  
  adb install AndroGoat.apk  
  Start Burp and install burp cert to device and test with chrome first.  
  On device goto network setting edit and add proxy with IP of base machine not the 127.0.  
  on burp listen on all interfaces  
  browse chrome - cert error.  
  adb push cacert.der /Storage/Download and goto settings on phone install copied ca it works chrome worked  
  
  
**Static analysis**  
1. network_security_confi.xml --- allows clearTexttrafficpermitted=true  
</details>

Insecure data storage 
1. shared preferernces stores username pass in cleartext
2. shared preferences - scores.xml can be modified to pass, however live modification failed so download and then push it back it worked took udpated values even though live edit cat showed updated value the app probably used cached better to always pull edit and push the file back
3. 




**Questions** ... 

1. What is external storage - anything outside of private sandbox such as /data/data/packagename - stricly private  
/storage/emulated/0/Android/data/packagename - semi-private, earlier was accessible via folder view now restricted but still exposed when plugged into a PC via USB 
/storage/emulated/0/Downloads/ (or Documents, Pictures). --- all shared folders

2. Why OWASP MASTG doesnt include checks for web attaks
OWASP MASTG is client side focused to address risks associated with android such as insecure storage, crypto, ipc flaws. should refer wstg and api guides for server side attacks

3. MASTG-TEST-0202 is already covered in MASTG-TEST-0200 checking extenally written files for sensitive and if they are encrypted why seperate check
  200 is dynamic analysis and 202 is static, if a flow is not executed during run any files written by hidden flow are missed or say the app deletes files during run after use etc

 4. The mindset for android app attack must change compared to web attack - guess why?
  rogue app can steal files/abuse other apps if weak, think app-to-app and not client to server, client side hardenings checked to reduce exposure if phone lost/hacked,
  The attack surface changes - hardcoded secrets which can be abused to access other users data, weak crypto - mim other users app traffic in same network easy, tamper client side protections with frida say for coupns etc.  

 5. What do bad actors look for ?
    exported activities, exported services, exported content providers, deeplink hijacking, exported broadcast receivers, R/W from external storage, World R/W files in external storage, sensitive data in internal files, sensitive data in databases, sensitive data output to logs, sensitive data sent via notification, sensitive data copied to clipboard, use of insecure 3rd party libraries, insecure webviews, hardcoded tokens/keys, injection via IPC, unencrypted http comms, custom insecure crypto  

6. MinSDK vs TargerSDK ?
  minSdkVersion controls whether a phone is allowed to install the app at all, while targetSdkVersion tells the phone's OS which Android security rules and behaviors to enforce while running that app.
If minSDK is 26(Android 8) and TargetSDK is 30(Android11), app doesnt insall on device lower than SDK26, if latest say SDK35 then it relaxes certain security restrictions so the older app doesnt crash.
When Google introduces a breaking security restriction (like requiring android:exported, blocking cleartext HTTP traffic, or enforcing Scoped Storage), it doesn't force existing apps to break overnight. Instead, Android checks the app's targetSdkVersion at runtime

7. So Does the phone come with multiple SDK to support backward compatibility ?
  No - android phone contains a single SDK,but includes if/else compatibility checks inside that checks apps target SDKversion
// Simplified example of how Android's single framework handles backward compatibility
if (app.targetSdkVersion >= 28) {
    blockCleartextHttpTraffic(); // Enforce modern Android 9+ security rule
} else {
    allowCleartextHttpTraffic(); // Preserve legacy Android 8 behavior so old apps don't crash
}  

8. Why do we need to use activity, services, content providers etc since we already have the code, are they like containers ?
Yes, you hit the nail on the head—Activities, Services, Broadcast Receivers, and Content Providers are standardized lifecycle "containers" (or entry points) that allow the Android OS to start, pause, kill, and communicate with specific parts of your code.

<img width="735" height="677" alt="image" src="https://github.com/user-attachments/assets/e428d253-ff11-4236-ad05-212643f0c0fa" />


9. What is the Ghost framework for android- set of tools to operate connected android on top of say adb and other tools.  
10. Is SSL pinning enabled for browsers - no not really since its built to communicate with target web servers, so for burp 1st thing check if browsable then ssl bypass check proxy erorrs on burp dashboard  
11. 





   



































