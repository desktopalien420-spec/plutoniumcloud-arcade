# Plutonium Arcade

Static HTML for Google Play listings and player support. GitHub Pages serves
the repository root on `main`. No JavaScript, analytics, embedded resources,
cookies set by the site, or build process. GitHub logs visitor IP addresses
for security. `_headers` applies only to hosts that support it.

## Public URLs

| Use | URL |
| --- | --- |
| Last Light privacy policy | https://desktopalien420-spec.github.io/plutoniumcloud-arcade/last-light-privacy.html |
| Last Light credits | https://desktopalien420-spec.github.io/plutoniumcloud-arcade/last-light-licenses.html |
| Studio and contact | https://desktopalien420-spec.github.io/plutoniumcloud-arcade/ |
| Coffee, 3D Fighter and Protect my Bike! | https://desktopalien420-spec.github.io/plutoniumcloud-arcade/privacy-policy.html |

The repository name is part of public URLs. Keep it stable. Link to the HTML
pages, not the GitHub editor or the Markdown source. Maintain the older
three-game policy in both HTML and Markdown and sync any external copies.
Last Light uses its own HTML policy. Review changes against the **actual
distributed app**, update the date and recheck the public links after pushing.

## Last Light release checks • 20 December 2026

Source review: `astra/last-light-expansion` at `0fd54a1`; rechecked Android
presets, credits and save fields on `revive/pathfinder` at `b03a0ef`.
This review did not include a signed release bundle. Treat the
following as release tasks, not proof of Play approval.

### Privacy and Play Console

1. Include an accessible **Privacy policy** link to the Last Light URL in
   Settings before uploading. Also enter it in Play Console → App content.
   Check the page without signing in. Keep the developer name, support
   address and intended teen/adult audience consistent with the listing.
   Complete the content rating and target audience questionnaires honestly,
   including horror themes. The account deletion requirement applies if
   account creation is added. This build has no game accounts.
2. Inventory every shipped SDK, merged manifest permission and any native
   code. The reviewed offline source uses local saves, no ad SDK, billing,
   separate analytics or network service. On-device processing alone does
   not count as collection for Data safety. Only choose “no collection or
   sharing” and “no ads” if the actual distributed versions qualify.
3. **Planned interstitials:** before distributing any ad-enabled build,
   replace the prospective wording in the policy with the exact active
   behavior, ad partners, choice controls and retention practices. Declare
   “contains ads” and update Data safety for all distributed versions.
   Review approximate location, device or other IDs, app interactions,
   crash logs, diagnostics and other performance data; assess collection,
   sharing, purposes, optionality and encryption against the SDK version
   and any mediation partners. Do not copy another game's answers.
4. Configure a certified consent management platform where required.
   With Google UMP, refresh consent information on launch, show any required
   form, check `canRequestAds()` before requesting ads and expose privacy
   options whenever required. Test consent, refusal, withdrawal, offline
   errors and regional choices. Review any SDK initialization that happens
   before consent. Use test ads in development. Show interstitials only
   at expected breaks, never over controls, at launch or mid-action.
5. **AdMob verification is pending.** Set up a developer website whose
   root you control. Publish the exact public seller line supplied by AdMob
   at `https://YOUR-HOST/app-ads.txt`. Use that website in the Play listing,
   make the file crawlable and verify it in AdMob. The GitHub project
   subdirectory alone cannot serve the host root. No seller ID is assumed.
   The privacy URL can stay on GitHub Pages.
6. No billing, rewarded ads or accounts were confirmed for Last Light.
   Review policy, SDKs, Play declarations and any deletion flow again if
   these change. Keep the privacy mailbox monitored; use support messages
   only to resolve requests and remove them when no longer needed, subject
   to legal obligations.

### Rights and packaging

- Keep the game’s in-app ship credit. Add **Credits & licenses** in the
  app, including the source, creator, CC BY link and changes shown on the
  credits page. Preserve applicable credit in promotional material using
  the model or adaptations, e.g. in the video description.
- Include `GODOT_LICENSE.txt` and `GODOT_COPYRIGHT.txt` in the game
  distribution and make them accessible offline. Explicitly include
  non-resource text files in Godot export filters, then inspect the bundle.
  These copies are from the official [Godot 4.8 stable source](https://github.com/godotengine/godot/tree/4.8-stable).
  Refresh when changing engine versions. Include any other Android plugin,
  SDK or library notices required by the final dependency set.
- [Astronaut by Jungle Jim](https://sketchfab.com/3d-models/astronaut-by-jungle-jim-c775a977606a4e4e990afe783c6bc845)
  is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep the
  [model attribution and adaptation notice](last-light-licenses.html#astronaut)
  in the release credits and credit the model in promotions using the sprites.
  The studio confirmed rights to the animation inputs and ownership of
  both soundtrack recordings and compositions. Keep source licenses and
  ownership evidence privately. Rendering software alone does not grant
  underlying model rights. Verify any restrictions on raw source archives,
  external promotion, third-party video or audio tools independently.
- Confirm the permanent package ID before first upload. Both APK and AAB
  presets use `com.desktopalien420.pathfinder`, `0.13.0-dev` and API 35.
  For a new phone game, target at least API 36,
  build a release Android App Bundle, protect the upload key, configure
  Play App Signing and check 16 KB page compatibility for all native
  libraries. Test the Play-installed build on internal testing, check any
  account-specific production testing requirements, and review pre-launch
  reports. Never commit credentials or signing keys.

### Official references

- [Google Play user data and privacy policy](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Data safety form](https://support.google.com/googleplay/android-developer/answer/10787469)
- [Mobile Ads SDK disclosures](https://developers.google.com/admob/android/privacy/play-data-disclosure)
- [UMP integration](https://developers.google.com/admob/android/privacy) · [Consent requirements](https://support.google.com/admob/answer/13554116)
- [AdMob app-ads.txt](https://support.google.com/admob/answer/9363762)
- [Target API policy](https://support.google.com/googleplay/android-developer/answer/11926878) · [16 KB support](https://developer.android.com/guide/practices/page-sizes)
- [Godot license compliance](https://docs.godotengine.org/en/stable/about/complying_with_licenses.html)
- [Cinevva generation rights, if AI-generated inputs were used](https://app.cinevva.com/legal/generation-rights)
