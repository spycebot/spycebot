# Profile README: project plan

This repository powers the profile page at [github.com/spycebot](https://github.com/spycebot).
GitHub displays the root `README.md` from the default branch, so whatever is on `main` is live.

## Goal

An informative, visually rich profile that shows employers what Shannon Douglas Ware can do,
backed by real repositories, live websites and past work.

## Ground rules

- **Evidence first.** Every skill listed should be traceable to a repository, website or role.
- **Honest labels.** Coursework, forks and tutorials are described as such.
- **Private work stays private.** Private projects may be summarised, but code, credentials, client
  details and internal names are not published. Each private project is approved by the owner
  before it is named here. Private links are omitted because visitors would get a 404.
- **No secrets in this repository.** Access tokens are kept outside the working tree.
- **Readable everywhere.** Light and dark themes, mobile widths, and alt text on images.

## Stages

### 1. Access

- [ ] Create a fine-grained personal access token: all repositories, read-only `Contents` and
      `Metadata`, short expiry
- [ ] Store it encrypted, outside this repository
- [ ] Confirm it can list public and private repositories
- [ ] Revoke it when the project is finished

### 2. Planning

- [x] Write this document

### 3. Repository review

- [ ] List every repository: purpose, languages, activity, original work or coursework
- [ ] Read the READMEs, code structure, tests and deployment setup
- [ ] Shortlist the strongest projects and the skills each one demonstrates
- [ ] Agree which private projects can be described publicly

### 4. Websites and career history

- [ ] Identify public websites and confirm that each one loads
- [ ] Review the LinkedIn profile for roles, education and certifications
- [ ] Confirm any details that cannot be verified from public sources

### 5. README

- [ ] Introduction: who, what, where, and how to make contact
- [ ] Skills grouped by area, each linked to evidence
- [ ] Featured projects, public and private
- [ ] Live websites
- [ ] Experience, education and certifications
- [ ] Visual elements that work in both light and dark themes

### 6. Verification

- [ ] Check every link
- [ ] Check the published profile on desktop and mobile, in light and dark themes

## Commit stages

1. Planning document
2. README content
3. Visual polish
4. Fixes from verification
