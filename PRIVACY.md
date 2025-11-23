# Privacy Policy for SpeakType

**Last Updated:** November 23, 2025

## Overview

SpeakType is designed with privacy as the top priority. This privacy policy explains our commitment to protecting your privacy and outlines what data we do (and don't) collect.

## Data Collection

**SpeakType does not collect, store, or transmit any personal data.**

Specifically:
- We do NOT collect voice recordings
- We do NOT collect transcribed text
- We do NOT collect usage statistics or analytics
- We do NOT collect device information
- We do NOT use tracking technologies
- We do NOT share any data with third parties

## How SpeakType Works

SpeakType operates entirely offline on your Mac:

1. **Voice Recording:** When you press the hotkey, your voice is temporarily recorded in your Mac's memory
2. **Transcription:** The audio is processed locally using an AI model stored on your Mac
3. **Text Output:** The transcribed text is inserted at your cursor
4. **Deletion:** The voice recording is immediately deleted from memory

**Your voice never leaves your Mac.**

## Data Storage

The only data stored locally on your Mac is:

- **AI Model:** The OpenAI Whisper model file (~1.5GB) downloaded once and stored in your app's container
- **Settings:** Your preferences (selected language, custom hotkey) stored in macOS UserDefaults
- **Install Date:** A timestamp stored in macOS Keychain for license verification purposes only

None of this data is transmitted or shared.

## Permissions

SpeakType requires the following macOS permissions:

- **Microphone Access:** Required to record your voice for transcription
- **Accessibility Access:** Required to insert transcribed text at your cursor
- **App Sandbox:** Enabled for additional security

These permissions are standard for dictation apps and are used solely for the app's core functionality.

## Third-Party Services

SpeakType does NOT use any third-party services, analytics, or tracking tools.

The app uses the OpenAI Whisper AI model, which:
- Runs entirely offline on your Mac
- Does NOT send data to OpenAI
- Does NOT require an OpenAI account
- Is open source and licensed under MIT License

## Internet Connection

SpeakType requires an internet connection ONLY for:
- Initial download of the AI model (~1.5GB, one-time)
- App Store updates (optional)

Once the model is downloaded, the app works completely offline. No internet connection is required for transcription.

## Children's Privacy

SpeakType does not knowingly collect any information from children under 13 years of age. The app is suitable for all ages.

## Changes to Privacy Policy

We may update this privacy policy from time to time. Any changes will be posted in this repository with an updated "Last Updated" date.

## Data Security

SpeakType is built with security in mind:
- App Sandbox enabled (macOS security feature)
- No network access required for operation
- All processing happens locally
- No cloud storage or transmission

## Your Rights

Since SpeakType does not collect any personal data, there is no data to:
- Request access to
- Request deletion of
- Request correction of
- Request transfer of

Your voice and transcriptions are processed locally and immediately discarded after use.

## Contact

If you have questions about this privacy policy, please:
- Open an issue in this repository
- Contact via the Mac App Store support page

## Compliance

This privacy policy complies with:
- Apple App Store Review Guidelines
- General Data Protection Regulation (GDPR)
- California Consumer Privacy Act (CCPA)

SpeakType's privacy-first approach means we don't collect data in the first place, making compliance straightforward.

---

**Summary:** SpeakType is designed to be completely private. Your voice stays on your Mac, and we don't collect any data. Period.
