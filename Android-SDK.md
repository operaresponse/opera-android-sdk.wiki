Get Started
===========

1. Download the [jar] (Library/opera-sdk.jar).

2. Copy the jar file into your libs folder. Be sure that the libs folder is on your build classpath. 

3. Setup your Ad Units in MoPub dashboard with either Line Items or a Network.

4. Optionally add entries for Proguard to skip opera sdk jar:

```
-dontwarn com.operamediaworks.android.*
-keep public class com.operamediaworks.android.** { *; }
```

Checkout the [Wiki](https://github.com/operaresponse/opera-android-sdk/wiki/Add-App-to-MoPub) for more details on optimizing your revenue with the Opera Android SDK.