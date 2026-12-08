# Alireza Afkari — GitHub Profile

This repository is designed to be uploaded as the special GitHub profile repository:

- GitHub username: `alirezaaf2006-sudo`
- Required repository name: `alirezaaf2006-sudo`
- Visibility: Public
- Default branch: `main`

## Profile contents

- Animated terminal-style header in dark and light themes.
- Six animated SVG panels for technology, learning path, projects, education, profile links, and GitHub activity.
- Contribution snake placeholder that is replaced by the GitHub Actions workflow after the first successful run.
- Live GitHub repository, follower, and streak badges.
- `profile.json` stores the confirmed profile details.
- `profile.png` is a temporary initials avatar, not a personal photo. Replace it with your own portrait when ready.

## Fix the existing GitHub repository name

The repository you shared is currently named `alirezaaf2006-sudo-` (with an extra trailing hyphen). For GitHub to display this README on your profile, rename that repository to exactly `alirezaaf2006-sudo`.

1. Open the existing repository: `https://github.com/alirezaaf2006-sudo/alirezaaf2006-sudo-`.
2. Open **Settings** → **General**.
3. Change **Repository name** to `alirezaaf2006-sudo` and save.
4. Extract this ZIP and open the extracted `alirezaaf2006-sudo-profile` folder in PowerShell.
5. Upload all files, including the hidden `.github` folder, to the renamed repository. The safest method is the Git commands in `راهنمای-آپلود.md`.
6. Open the repository's **Actions** tab, enable workflows if GitHub asks, then run **Update contribution snake** with **Run workflow**.

The README and image URLs in this package are configured for `alirezaaf2006-sudo/alirezaaf2006-sudo` on the `main` branch.

## Local editing

Install dependencies and rebuild the SVG panels:

```bash
python -m pip install -r requirements.txt
python build_profile.py
python scripts/fix_alignment.py
python scripts/widen_canvas.py
python scripts/build_sections.py
```

After changing the username in `profile.json`, update the workflow repository owner only if the repository itself is moved to another account. The profile README pulls its image and stats URLs from the configured username.

## Personal photo

Replace `profile.png` with your own image and keep one of these names: `profile.jpg`, `profile.jpeg`, `profile.png`, or `profile.webp`. The build script converts it into the ASCII portrait in the animated header. Remove any older profile image before rebuilding so the new one is selected.

## Privacy and accuracy

No email address, phone number, LinkedIn profile, work history, certifications, GPA, or advanced skill level has been invented. Add those details only when you choose to publish them.
