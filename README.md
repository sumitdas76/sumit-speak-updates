# Sumit Speak — update manifest

This repo is the entire update infrastructure for the Sumit Speak
dictation app. The app fetches `manifest.json` at startup (at most once a
day) and offers an update when a model's `version` differs from what the
user has installed.

## Publishing an update

1. Edit `manifest.json` in the browser.
2. Bump the `version` string of the model you're updating (any change
   counts), adjust `size_mb`, and write a one-line `note` — it is the only
   text users see, and it must never name the model.
3. Commit. The commit is the notification.

## Rolling back

Revert the commit. Users who already updated keep their version; users who
undid it are never re-offered a suppressed version.
