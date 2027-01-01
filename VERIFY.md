# Verify this release



Only use the official release page: https://github.com/PugShiftLabs/Files/releases



* PugShift File Manager 0.10.1, version code 52

* Android package: com.pugshift.files

* APK: PS-Files-Mobile-0.10.1.apk

* Exact size: 5211461 bytes

* APK SHA-256: `046fec5df0733d0541a27248a8fea680e125abb518c2da318f83f4c49d1b8c3d`

* Signing certificate SHA-256: `1f1fcb8eb5b444891fbc23c50e421cf303b333fc9ea4a2ac1404c6644972cdd8`



Check the downloaded APK hash on Windows:



```powershell

Get-FileHash -Algorithm SHA256 .\PS-Files-Mobile-0.10.1.apk

```



With Android SDK Build Tools installed, check the APK certificate:



```text

apksigner verify --verbose --print-certs PS-Files-Mobile-0.10.1.apk

```



Compare both fingerprints with the official source. A hash is only useful when obtained

from a trusted independent source. The in-app signature check is not unbreakable DRM.





