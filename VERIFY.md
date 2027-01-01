# Verify this release



Only use the official release page: https://github.com/PugShiftLabs/Files/releases



* PugShift File Manager 0.10.0, version code 51

* Android package: com.pugshift.files

* APK: PS-Files-Mobile-0.10.0.apk

* Exact size: 5199173 bytes

* APK SHA-256: `4c000a9b02d725ea682e84fcf200dc82b91473f1fca729dd84708f2450aabe14`

* Signing certificate SHA-256: `1f1fcb8eb5b444891fbc23c50e421cf303b333fc9ea4a2ac1404c6644972cdd8`



Check the downloaded APK hash on Windows:



```powershell

Get-FileHash -Algorithm SHA256 .\PS-Files-Mobile-0.10.0.apk

```



With Android SDK Build Tools installed, check the APK certificate:



```text

apksigner verify --verbose --print-certs PS-Files-Mobile-0.10.0.apk

```



Compare both fingerprints with the official source. A hash is only useful when obtained

from a trusted independent source. The in-app signature check is not unbreakable DRM.





