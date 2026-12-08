# Nadia Gamez — portfolio site

Live at https://nadiagamez.github.io

## How to update the website (no code needed)

1. Go to **https://app.pagescms.org** and click **Sign in with GitHub**. Use the `nadiagamez` GitHub account.
2. The first time only: GitHub asks you to install or authorize Pages CMS. Choose **Only select repositories**, pick **nadiagamez.github.io**, and approve.
3. Open **nadiagamez.github.io** from your list of projects.
4. The left sidebar lists each part of the site: *Top of page*, *About me*, *Resume*, *Cover letter*, *Recommendations*, *Credentials*, *Work samples*, and *Contact and footer*. Click one to open its form.
5. Change the words, then click **Save** (top right).
6. Wait one or two minutes, then refresh https://nadiagamez.github.io to see the change.

### Tips

- **Lists** (resume entries, lessons, quotes, skills): use **Add** to add an item, the trash icon to remove one, and drag the handle to reorder. Click an item's title to open it.
- **Bold, italics, headings and bullet lists** work in the larger text boxes (About me, cover letter, lesson write-ups) using the toolbar.
- **Photos:** click the photo field and upload a new picture. Keep children's faces and names off the site.
- **PDFs** (resume, cover letter, lesson plans): use the PDF field to upload a file. Leave it empty to hide the button.
- **Quotes:** type them without quote marks. The site adds them.
- **Credentials:** pick the badge color (green = earned, orange = in progress or renewal due, outline = planned) and type the badge text.
- **Privacy:** keep using initials or roles for mentors and recommenders (Ms. F., Mrs. O., J. C.) and "a local private school" / "a local church".

### Made a mistake?

Every save is kept. Open the item again and fix it, or ask for help restoring an earlier version from the repository's history on GitHub.

## For whoever maintains the code

- The words live in `_data/*.yml` (one file per tab). Photos live in `images/`, uploaded PDFs in `files/`.
- `index.html` is the layout only; GitHub Pages (Jekyll) fills it in from `_data` when the site builds.
- `.pages.yml` defines the editing forms in Pages CMS.
- Lesson write-ups, the About text and letters are Markdown.
