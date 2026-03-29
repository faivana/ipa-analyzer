# ipa-analyzer
A static analysis and repackaging detection tool for iOS IPA files.

A command-line tool for those who download IPAs from different, possibly untrusted and unverified sources. 

## Features
- Scans for known SDKs and trackers bundled inside 
- Detects malware indicators
- Checks for dangerous permissions and entitlements the app is requesting
- Checks if the app has been modified from its original

## Prerequisites 
- JDK 17 or higher
- C compiler (Mac:  `clang` via Xcode Command Line Tools)
- Git

## Installation
steps coming soon

## Usage
```zsh
$ ipa-analyzer scan MyApp.ipa

SDKs detected: 0
Malware detected: 2
   - SomeMalware: description
     
Entitlements: 
   - entitlemnt.name: description
     
Modifications: 
   - change detected: description

WARNING: This IPA may be unsafe. We recommend deleting it immediately.
```

## Built with
- Java
- C
