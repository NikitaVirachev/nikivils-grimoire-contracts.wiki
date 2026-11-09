# Publishing new versions

This page describes how to publish a new version of:

```text
@nikivils/grimoire-contracts
```

## 1. Decide which version to release

The package uses semantic versioning:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
0.1.3
```

Use:

```bash
npm version patch
```

for bug fixes and small changes that do not change the public API.

Example:

```text
0.1.0 → 0.1.1
```

Use:

```bash
npm version minor
```

for new backwards-compatible functionality, such as adding a new schema or DTO.

Example:

```text
0.1.1 → 0.2.0
```

Use:

```bash
npm version major
```

for breaking changes that require consumers to update their code.

Example:

```text
1.4.0 → 2.0.0
```

For the current `0.x` development stage, use `minor` for significant contract changes and `patch` for fixes unless there is a reason to follow a different convention.

---

## 2. Make sure the working tree is ready

Before releasing, check Git:

```bash
git status
```

Make sure the intended source changes have been committed.

Optionally update the local branch:

```bash
git pull
```

---

## 3. Build the package

Run:

```bash
npm run build
```

The build should produce the package files in `dist`, for example:

```text
dist/
├── index.mjs
├── index.cjs
├── index.d.mts
└── index.d.cts
```

The build must finish without errors.

---

## 4. Inspect what will be published

Run:

```bash
npm pack --dry-run
```

Check that the tarball contains only the files that should be published.

Expected files include:

```text
README.md
package.json
dist/index.mjs
dist/index.cjs
dist/index.d.mts
dist/index.d.cts
```

Do not publish secrets, `.env` files, local configuration or unnecessary development files.

---

## 5. Bump the package version

Choose one:

```bash
npm version patch
```

```bash
npm version minor
```

```bash
npm version major
```

For example:

```bash
npm version patch
```

may change:

```text
0.1.0 → 0.1.1
```

`npm version` also creates a Git version commit and tag when Git version tagging is enabled.

Check:

```bash
git log -1
git tag
```

---

## 6. Publish to npm

For a normal manual release:

```bash
npm publish --access public
```

The package is scoped as:

```text
@nikivils/grimoire-contracts
```

so `--access public` makes the published package publicly installable.

Publishing requires npm authentication with the required publishing security, such as 2FA.

If `prepublishOnly` is configured in `package.json`:

```json
{
  "scripts": {
    "build": "tsdown",
    "prepublishOnly": "npm run build"
  }
}
```

npm will rebuild the package automatically immediately before publishing.

---

## 7. Push the release commit and Git tag

After npm publishing succeeds:

```bash
git push
git push --tags
```

Alternatively:

```bash
git push --follow-tags
```

This keeps the Git repository and the published npm version in sync.

---

## 8. Verify the published version

Check the latest version:

```bash
npm view @nikivils/grimoire-contracts version
```

For example:

```text
0.1.1
```

You can also inspect all published versions:

```bash
npm view @nikivils/grimoire-contracts versions
```

---

## 9. Update consumers

Update the package in the backend:

```bash
npm install @nikivils/grimoire-contracts@latest
```

Then update it in the frontend:

```bash
npm install @nikivils/grimoire-contracts@latest
```

Check the installed version with:

```bash
npm ls @nikivils/grimoire-contracts
```

Both repositories should normally use the same contracts version.

---

# Short release checklist

For a normal patch release:

```bash
npm run build
npm pack --dry-run
npm version patch
npm publish --access public
git push --follow-tags
```

Then in both consumer projects:

```bash
npm install @nikivils/grimoire-contracts@latest
```

---

# Staged publishing

npm also supports staged publishing.

Instead of publishing immediately:

```bash
npm stage publish
```

List staged releases:

```bash
npm stage list @nikivils/grimoire-contracts
```

After the automated validation finishes, approve the staged release:

```bash
npm stage approve <stage-id>
```

Approval requires 2FA.

Use staged publishing when an explicit review step before making the package live is useful. For normal manual development releases, direct publishing is simpler:

```bash
npm publish --access public
```

---

# Important notes

A published `package@version` is unique.

If:

```text
@nikivils/grimoire-contracts@0.1.1
```

has already been published, do not try to publish `0.1.1` again.

Create a new version instead:

```bash
npm version patch
```

and publish that version.

Avoid unpublishing and republishing versions as part of the normal development workflow.

The shared contracts package should contain API contracts such as:

```text
Zod schemas
DTO types
request types
response types
shared API primitives
```

It should not contain backend-specific implementation details such as:

```text
Mongoose models
Express Request objects
Multer types
GridFS storage code
controllers
services
```