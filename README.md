# ci-workflows

Shared GitHub Actions for DevConex repos. One reusable workflow deploys the calling repo to Vercel, using the repo name as the Vercel project name (created on first deploy, reused afterwards).

## Layout

- `.github/workflows/vercel-deploy.yml`: the reusable workflow. It must stay in `.github/workflows/`, because GitHub only lets other repos call workflows from there.
- `vercel/deploy.yml`: the caller file a site repo puts at `.github/workflows/deploy.yml`. It holds only the triggers and one `uses:` line, so every deploy step stays here.
- `vercel/vercel.json`: Next.js config for the site repo root
- `aws/setup.sh`: one-time AWS setup (OIDC provider, IAM role, SSM parameter)

## Where the secrets come from

- Vercel token: AWS SSM SecureString `/devconex/vercel/token` (created by `aws/setup.sh`), read in the "Read Vercel token from SSM" step.
- AWS credentials: none stored. GitHub OIDC gives short-lived credentials for the role.
- Vercel slug and role ARN: non-secret defaults in `vercel-deploy.yml`.
- No GitHub secrets or variables are used.

## One-time setup

1. Create a team-scoped Vercel token at https://vercel.com/account/tokens.
2. With AWS admin credentials: `bash aws/setup.sh us-east-1`.
3. Commit, push, then `git tag -f v1 && git push -f origin v1`.

## Add a site

Put `vercel/deploy.yml` at `.github/workflows/deploy.yml` and `vercel/vercel.json` at the repo root. Push to `main`.

A site repo needs its own `deploy.yml`, because GitHub only starts workflows from files in that repo. The file only calls `vercel-deploy.yml@v1`, so changes to the deploy steps here reach every site once `v1` is moved, with no edits in the site repos.

## Notes

- Push to `main` is a production deploy, pull requests are previews, manual runs work on `main` only.
- The repo must be public so private repos can call the workflow.
- Any repo in the org can assume the role (trust policy matches `repo:<org>/*`).
- Vercel Hobby is non-commercial only; client sites need a Pro team in `vercel_scope`.
- Renaming a repo creates a new Vercel project.
