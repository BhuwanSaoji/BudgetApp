# Patches

The build unzips `spendsense-android.zip`, then applies every `*.patch` file here before it builds.

- `android-refund-and-widget.patch`: picks up refund SMS, reads "Rs:85.00" and SBI amounts with no currency, and adds the SpendSense home-screen widget.

When you upload a new `spendsense-android.zip` that already has these changes, delete the patch file, or the build will stop.
