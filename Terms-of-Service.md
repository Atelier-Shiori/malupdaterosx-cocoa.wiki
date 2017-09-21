This is the terms of service when using the default API server.

**Limits on Usage** You may use the Unofficial MAL API server (malapi.ateliershiori.moe) freely with official builds of MAL Updater OS X and MAL Library without restrictions. You may not use this API server if you self-compiled versions. If you are caught using the official API server on an unofficial copy, a cease and desist will be sent.

You can check the code signature using the terminal. The authority must match the output below.

```kirikansharos-Mac-Pro:~ kirimasharo$ codesign -dv --verbose=4 /Applications/MAL\ Updater\ OS\ X.app 
Executable=/Applications/MAL Updater OS X.app/Contents/MacOS/MAL Updater OS X
Identifier=com.chikorita157.MAL-Updater-OS-X
Format=app bundle with Mach-O thin (x86_64)
CodeDirectory v=20200 size=6977 flags=0x0(none) hashes=210+5 location=embedded
OSPlatform=36
OSSDKVersion=658432
OSVersionMin=657664
Hash type=sha256 size=32
CandidateCDHash sha1=5a4c41fd91c767971ba59ceb0beb3beb5d34e25d
CandidateCDHash sha256=459ff441fd386223136431a3ddeab2dc026c44b3
Hash choices=sha1,sha256
Page size=4096
CDHash=459ff441fd386223136431a3ddeab2dc026c44b3
Signature size=8905
Authority=Developer ID Application: James Moy (9HDZTER525)
Authority=Developer ID Certification Authority
Authority=Apple Root CA
Timestamp=2017/09/02 午後0:46:32
Info.plist entries=32
TeamIdentifier=9HDZTER525
Sealed Resources version=2 rules=13 files=41
Internal requirements count=1 size=228```

**Usage of Account Data** The Unofficial MAL API server does not store user credentials. Account information is only used to retrieve data from MyAnimeList in a usable format that the application can use and perform update operations.

**Other Application Access to the MAL API server** While access to the server for other uses besides official copies of MAL Updater OS X and MAL Library, you may use the MAL API server for a yearly fee. The fee is used to upkeep the server. Send an email to ateliershiori@chikorita157.com if you are interested. 