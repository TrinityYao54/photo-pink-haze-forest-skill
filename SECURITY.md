# Security and privacy

This repository must remain free of private photos, generated portraits, EXIF data, local paths, credentials, and other personal information.

## Reporting

If private data or a secret is accidentally committed, do not quote or repost it in a public issue. Contact the repository owner privately or use GitHub's private vulnerability reporting feature when available.

## Maintainer checklist

- Review `git status` and `git diff --cached` before every push.
- Confirm `git ls-files` contains only intended text files.
- Scan tracked text for secrets, email addresses, usernames, and absolute paths.
- Reject photo, RAW, video, audio, archive, output, and generated-image files unless they are explicitly approved for public release.
- Use a GitHub noreply address for commit metadata.
