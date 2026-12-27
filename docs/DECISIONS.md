# Decisions
Separate distribution from private source to expose only install metadata, icon and unsigned IPA. Signing is performed by the installer. Publisher verifies artifact identity and version history; do not hand-edit a release into existence. Owner-authorized manual publication only; no GitHub Actions. Build and publisher implementation belong to the iOS source repository.
