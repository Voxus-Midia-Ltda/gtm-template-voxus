# Changelog

What changed in each version of the Voxus Campaign template, newest first, and whether you need
to do anything.

## 1.0.3 (2026-12-01)

- The template's terms of service text now matches the Community Template Gallery's wording
  exactly. Nothing changes in how it works; nothing to do.

## 1.0.2 (2026-12-01)

- The help text of "What this variable returns" now describes the setup in this README: an
  "Augment event" transformation, instead of editing your GA4 tag's parameters. Nothing to do if
  your setup already uses the transformation.

## 1.0.1 (2026-11-30)

- Fixed: when the Voxus tag had recorded another paid media in the last 24 hours, Voxus was never
  credited, even when its ad was seen more recently. Nothing to do: update the template.

## 1.0.0 (2026-11-30)

- First release. Credits Voxus in GA4 for visits that started after a Voxus ad, on the hit that
  opens the session, in your server container.
- When the visitor's browser clock, or Voxus's, runs ahead of your server's, the other paid media
  or Voxus ad view it timed now counts as just now instead of being ignored, so the most recent
  one is credited. Nothing to do.
