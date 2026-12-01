# CHR website template

Template for the website of the Computational Humanities Research conference, built
with [Hugo](https://gohugo.io/). The content is written in Markdown in `content/`, the
theme is in `themes/chr/`. Layout, page structure and texts follow the most recent
edition: after a conference, bring improvements back into this template.

## Start a new edition

1. **Create the repository.** Make a new repository `cohure/CHR[YEAR]-website` from this
   template. Do not announce a location here or there before it is public: the
   repositories are public.
2. **Configure.** In `config.toml`, replace `YEAR` in `baseURL` (written without brackets,
   which are not valid in a URL) and the other placeholders. Replace `[YEAR]` in
   `themes/chr/static/CNAME`, `package.json` and `package-lock.json` too.
3. **Choose the colours.** Set `color1` and `color2` in `config.toml`. That is the only
   place. `color1` is used for links and headings of boxes and has to be readable on white.
4. **Replace the images.** `themes/chr/static/images/hero.svg` is a neutral line drawing
   behind the title: replace it by one of the city. The news page uses
   `images/announce/placeholder.svg` until there are real images. Logos for the footer can be
   added with `[[params.logos]]` in `config.toml`.
5. **Fill in the placeholders** in `content/`. List what is left with

   ```bash
   grep -rnE '\[[A-Z]{2,}( [A-Z]+)*(:[^]]*)?\]' content config.toml package.json package-lock.json themes/chr/static/CNAME
   ```

   | Placeholder | Meaning |
   | --- | --- |
   | `[YEAR]` | year of the conference |
   | `[NUMBER]` | number of the edition, e.g. Tenth |
   | `[DATE]` | dates of the conference; other dates are named, e.g. `[DATE: notification]` |
   | `[LOCATION]` | city and country; `[LOCATION: building]` etc. where more is needed |
   | `[HOST]` | organising institution |
   | `[SPONSOR]`, `[AMOUNT]`, `[NAME]`, `[URL]`, ... | as described by the text around them |

6. **Decide on the policies** marked `[TO DECIDE]`, and replace each `todecide` block by the
   decision. They concern online participation, remote presentation and accepted papers
   without a registered author. List them with `grep -rn 'todecide' content`.
7. **Check every statement.** Texts without placeholders (fees that include lunch, group
   dinners, half-day workshops, session times, page limits) come from the previous edition
   and may not hold for yours. Pages also say that registration is open.
8. **Update the general pages**: add the previous edition to `content/archive.md` and to the
   list of proceedings in `content/cfp.md`, and check the code of conduct, the EasyChair
   link and the submission rules against the current ones. Check that the national
   emergency number is in the code of conduct.
9. **Publish pages one by one.** Pages that are not ready have `draft: true`. Remove that
   line when a page is ready: menu items and boxes linking to it then appear by themselves.
   Links in running text do not, so publish pages that link to each other together
   (registration, bursaries, workshops, EDI, code of conduct).
10. **Build and publish.** Run `hugo` and commit the `docs/` folder. Then set GitHub Pages to
    serve `docs/` on the main branch, and turn on *Enforce HTTPS*.

| When | Pages |
| --- | --- |
| Start | `_index.md`, `news.md`, `code-of-conduct.md`, `people.md`, `edi.md` |
| Call for papers | `cfp.md`, `reviewer-instructions.md`, `bursaries.md` |
| Before notification | `venue/`, `registration.md`, `keynotes.md` |
| After notification | `workshops.md`, `programme.md` |

## Working on the site

- `hugo server -D` shows the site locally, including drafts; `hugo server` shows what will
  be published.
- `hugo` builds the site in `docs/`, the folder served by GitHub Pages. Hugo does not remove
  old files: use `hugo --cleanDestinationDir` after deleting or renaming a page.
- Shortcodes: `programme-day` (a day in the programme), `banners` and `banner` (boxes linking
  to pages), `todecide` (a policy that is not decided yet).
- `npm run serve` and `npm run build` use the Hugo version in `package.json`.
