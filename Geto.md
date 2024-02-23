# Installation

Download the Geto APK
from [Releases](https://github.com/JackEblan/Geto/releases). You
can also download the app-debug APK
from [GitHub Actions](https://github.com/JackEblan/Geto/actions).

This guide is only for Android 11+ without using computer.
For Android 10 and below, [This Youtube tutorial](https://www.youtube.com/watch?v=k4k297qItY4) can
help you.

1. **Install Shizuku and aShell:**
    - Download and
      install [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api&hl=en&gl=US)
      and [aShell](https://play.google.com/store/apps/details?id=in.sunilpaulmathew.ashell&hl=en&gl=US&pli=1)
      from the Google Play Store.

2. **Set Up Shizuku:**
    - Refer to the Shizuku documentation or follow the
      guidelines [here](https://shizuku.rikka.app/guide/setup/) to properly configure Shizuku.

3. **Open aShell:**
    - Launch aShell on your device. If the app does not show any errors then Shizuku service is
      working properly.

4. **Grant Necessary Permissions:**
    - In the aShell command box, enter the following command and press Enter:
      ```bash
      pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
      ```
    - Ensure that no errors are reported during the execution of the command.

5. **Start Using Geto:**
    - If the permission is granted successfully, you can now start using Geto without any issues.
