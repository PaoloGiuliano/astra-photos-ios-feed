# Astra Photos distribution feed
Public-facing JSON metadata, icon and unsigned IPA release assets. No application source or runtime.
[Source repository](https://github.com/PaoloGiuliano/astra-photos-ios).

## Read by task
- Current publication: [STATUS](docs/STATUS.md).
- Feed contract: [ARCHITECTURE](docs/ARCHITECTURE.md).
- Publication policy: [DECISIONS](docs/DECISIONS.md).
- Build/publish: [iOS RELEASE](https://github.com/PaoloGiuliano/astra-photos-ios/blob/main/docs/RELEASE.md).

## Files and checks
apps.json: canonical feed metadata; icon.png: app icon. Release assets are managed by the iOS publisher.
No independent build. Read-only JSON syntax check: python3 -m json.tool apps.json >/dev/null
Publisher self-test in iOS checkout: python3 scripts/publish_altstore.py --self-test
Verify published asset size/hash/version against metadata before claiming release success.

## Rules
- No GitHub Actions; owner disabled them 2026-12-27. No automatic publishing.
- Documentation changes via fresh branch and PR; [skip ci]. Publisher-managed release updates follow iOS RELEASE.
- Never hand-edit release metadata to pretend a build exists. No credentials, private source or personal deployment details.
- Report code/docs disagreement; update affected docs in same PR. Distinguish source, published and installed.
