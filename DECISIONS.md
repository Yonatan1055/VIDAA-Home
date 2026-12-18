# Decisions and references

## Starting approach

Build an independent launcher preview and a replaceable adapter for authorized VIDAA controls. The preview must work without TV access. This is a working direction pending hardware tests. A launcher does not guarantee OS-wide ad removal or permanent replacement of the Home button.

## Candidates to review

- [CleanYourTV VIDAA](https://github.com/gilbertmsipha/cleanyourtv-vidaa) is the first candidate for web launcher and helper behavior. Its U9 report covers a different firmware. Verify whether a helper must stay awake for native apps and automatic opening. Test direct HDMI selection separately from an input menu.
- [Sidee](https://github.com/Empi9245/Sidee) documents on-screen PIN pairing and web tiles. Verify supported tile choices and Mac compatibility before choosing it.
- [VIDAA Launcher](https://github.com/Zfinix/vidaa-launcher) provides UI and input-switching references. Use the interaction ideas only where compatible with supported pairing.
- [Sony's Apple Music guide](https://www.playstation.com/he-il/support/subscriptions/set-up-apple-music/) covers the PS5 fallback.

No upstream code has been imported. Review each license and pin exact commits before reuse. No public hosting or unattended service required for the preview. Prefer local operation and keep the original launcher available.
