> [!TIP]
> Geto v1.16.5 can now grant itself with WRITE_SECURE_SETTINGS so you don't need any third party apps. You just have to run Shizuku service.

Download and install [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api&hl=en&gl=US) and [aShell](https://play.google.com/store/apps/details?id=in.sunilpaulmathew.ashell&hl=en&gl=US&pli=1) from the Google Play Store.

Refer to the Shizuku documentation or follow the guidelines [here](https://shizuku.rikka.app/guide/setup/) to properly configure Shizuku.

Launch aShell on your device. If the app does not show any errors then Shizuku service is working properly.

In the aShell command box, enter the following command,

```bash 
pm grant com.android.geto android.permission.WRITE_SECURE_SETTINGS
```

> [!TIP]
> Ensure that no errors are reported during the execution of the command.

If the permission is granted successfully, you can now start using Geto without any issues.