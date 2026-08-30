# Security and privacy

This repository must remain free of private photos, unauthorized portraits, EXIF data, local paths, credentials, and other personal information.

The only approved media location is `examples/public/`. Every file there must be explicitly authorized, use a neutral filename, and be pixel-only re-encoded before publication. AI identity replacement, masking, or other privacy treatment must be disclosed in the README.

## Reporting

If private data or a secret is accidentally committed, do not quote or repost it in a public issue. Contact the repository owner privately or use GitHub's private vulnerability reporting feature when available.

## Maintainer checklist

- Review `git status` and `git diff --cached` before every push.
- Confirm `git ls-files` contains only intended text files and reviewed files under `examples/public/`.
- Scan tracked text for secrets, email addresses, usernames, and absolute paths.
- Reject photo, RAW, video, audio, archive, output, and generated-image files unless they are explicitly approved, sanitized, neutrally named, and stored under `examples/public/`.
- Confirm public PNGs contain no EXIF, GPS, XMP, text, camera/device, timestamp, software, or provenance chunks.
- Use a GitHub noreply address for commit metadata.
