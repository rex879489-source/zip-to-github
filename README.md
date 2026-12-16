# ZIP to GitHub Uploader

A single-page tool that unzips a `.zip` file in your browser and uploads its contents to a GitHub repository, so you can get a project onto GitHub without using git.

Everything runs client-side in `index.html`. There is no server, and your token is only sent to `api.github.com`.

## How it works

1. You enter a GitHub fine-grained token, your username, and the name of an existing repository.
2. You pick a `.zip` file.
3. The page unzips it in memory with [JSZip](https://stuk.github.io/jszip/) and skips folders.
4. It checks that the repository exists and that the token can access it.
5. It uploads each file with the GitHub Contents API (`PUT /repos/{user}/{repo}/contents/{path}`), showing progress as it goes.

## Usage

1. Create an empty repository on GitHub.
2. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) limited to that repository, with **Contents: Read and write** permission.
3. Open `index.html` in a browser, or serve it with GitHub Pages.
4. Fill in the token, username, and repository name, choose your ZIP, and click **Upload and Push**.

## Limitations

- **New files only.** The upload does not send a file SHA, so files that already exist in the repository will fail. Use an empty repository.
- **One commit per file.** Each file becomes its own commit, with the message `Add <path> via Zip Uploader`.
- **Default branch only.** Files go to the repository's default branch.
- **Stops on error.** The first failed upload halts the run. Files uploaded before the error stay in the repository.
- **Size limits.** Large files or very large ZIPs may fail because of browser memory or GitHub API limits.
- **Internet required.** Tailwind CSS and JSZip are loaded from CDNs.

## Security

- Use a fine-grained token scoped to a single repository, and revoke it when you're done.
- The token is typed into a password field and is not stored by the page.
- Only use the tool from a copy of the page you trust, since it handles your token.

## Built with

- HTML and vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [JSZip](https://stuk.github.io/jszip/) 3.10.1 (CDN)
