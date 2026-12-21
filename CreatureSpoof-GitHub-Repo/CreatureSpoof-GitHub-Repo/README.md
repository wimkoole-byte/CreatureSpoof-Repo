# CreatureSpoof Sileo repository

## Publish with GitHub Pages

1. Create a **public** GitHub repository named `CreatureSpoof-Repo`.
2. Upload the contents of this folder to the repository's `main` branch.
   Make sure the `.github` folder is included.
3. In the GitHub repository, open **Settings → Pages**.
4. Under **Build and deployment → Source**, select **GitHub Actions**.
5. Open **Actions** and wait for `Build and publish Sileo repository` to finish.

Your repository URL will be:

`https://YOUR-GITHUB-USERNAME.github.io/CreatureSpoof-Repo/`

Add that URL in Sileo under **Sources → Add**.

## Add a package

Copy your own compatible, rootless `.deb` package into `repo/debs/`, then
commit and push it to `main`. The workflow regenerates `Packages` and
`Packages.gz` and republishes the repository.

The repository index is generated automatically. Do not manually create
`Packages`, `Packages.gz`, or `Release`.

Only publish software you own or are authorized to distribute. Do not include
credentials, signing keys, or private information in this public repository.
