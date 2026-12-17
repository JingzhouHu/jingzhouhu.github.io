# Research update release checklist

The visual foundation is ready to publish independently of future research announcements. Prepare subsequent content updates in a branch, then merge when the public materials are ready. There is no automatic release schedule.

## Add the research update

- Add only work cleared for public display to `_data/selected_publications.yml`. Choose a stable ID and use `featured: true` for homepage selections.
- Verify the title, author order, role, venue, year, and status. For accepted work without a final link, omit `url` and check that both pages display a plain title.
- Add available `code_url`, `project_url`, and `bibtex` fields. Do not publish empty or speculative links.
- Check contribution text and research notes against public materials. Inspect each figure and its alt text at thumbnail size.
- Update the biography and research focus only where the public work supports the change.
- Keep unpublished drafts unpublished. Complete `_pages/more.md` before setting `published: true`; remove `sitemap: false` when the page is ready to be indexed.

## Verify and publish

- Incorporate any intervening changes from the deployment branch and resolve conflicts.
- Run the production build and local-link check in the README; confirm the pull-request checks pass.
- Inspect the homepage and Publications page on desktop and a narrow mobile screen. Check keyboard focus and profile links.
- Verify paper, code, project, Scholar, and LinkedIn URLs manually. Check any newly added BibTeX against the source publication.
- Confirm `/me/` redirects to the homepage and `/me/publications/` redirects to Publications.
- Review the complete diff, then merge when ready to publish through GitHub Pages.
- After deployment, verify the live pages and redirects before using the site in an announcement.

`docs/` and `scripts/` are excluded from the generated website.
