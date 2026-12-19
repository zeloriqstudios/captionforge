# Contributing to CaptionForge

Thank you for helping CaptionForge grow! This is a small, beginner-friendly open-source project: a free caption and hashtag generator for creators, in English and Manglish. First-time contributors are very welcome.

## Ways to contribute

- **Add captions** — pick an open issue labelled [`good first issue`](https://github.com/zeloriqstudios/captionforge/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), most of which ask for 5 captions in a new category.
- **Fix bugs** — report anything that does not work, or send a fix.
- **Improve the interface** — accessibility, mobile layout and clarity improvements are welcome.
- **Improve the docs** — corrections and clearer instructions in `README.md` or this file.

## Before you start

1. Check the [open issues](https://github.com/zeloriqstudios/captionforge/issues) so two people do not do the same work.
2. Comment on the issue you want, for example: "I would like to work on this."
3. Wait for a maintainer to assign it to you if you are unsure — or just open a pull request if the issue is clearly unclaimed.

## Local setup

There is no build step and nothing to install. CaptionForge is a single file: `index.html`.

```bash
git clone https://github.com/zeloriqstudios/captionforge.git
cd captionforge
```

Then open `index.html` in your browser. If you prefer a local server:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Making a change

1. Fork the repository and clone your fork.
2. Create a branch with a clear name:

   ```bash
   git checkout -b add-birthday-captions
   ```

3. Make your change (see below for caption categories).
4. Test it in your browser (see the checklist below).
5. Commit with a clear message, push your branch, and open a pull request against `main`.
6. In the pull request description, mention the issue, for example `Closes #1`.

## Adding a caption category

Each category needs **two small edits in `index.html`**:

### 1. Add an option to the mood dropdown

Find `<select id="mood">` and add an option alongside the existing ones. The `value` must be lowercase, with no spaces:

```html
<option value="birthday">Birthday 🎂</option>
```

### 2. Add the captions to the data object

Find `const data = { ... }` and add an entry with the **same name** as the option value, following the pattern of the existing categories:

```js
birthday: {
  en: ["caption 1", "caption 2", "caption 3", "caption 4", "caption 5"],
  ml: ["Manglish version 1", "Manglish version 2", "Manglish version 3", "Manglish version 4", "Manglish version 5"],
  tags: "#Birthday #BirthdayVibes #Celebration"
},
```

### Caption guidelines

- Write **5 original captions** — please do not copy captions from other websites or apps.
- Provide both `en` (English) and `ml` (Manglish) versions, 5 of each, so both language options work.
- Keep captions short, positive and suitable for everyone.
- Add 3–5 relevant hashtags in `tags`.
- Avoid backticks and `${...}` inside captions, as these can break the JavaScript.
- Mind the commas and quotation marks so the JavaScript stays valid.

## Testing checklist

Before opening your pull request, open `index.html` in a browser and check:

- [ ] Your new category appears in the mood dropdown
- [ ] **Generate** shows one of your captions with hashtags, in both English and Manglish
- [ ] The **Copy** button copies the caption
- [ ] The existing categories (Cool, Sad, Happy, Friends, College, Travel, Gym) still work
- [ ] The page still looks right on a narrow/mobile screen

## Pull request guidelines

- Keep each pull request focused on one issue or one small improvement.
- Use a clear title, for example `Add 5 Birthday captions`.
- Explain what you changed and how you tested it.
- Be patient and polite in review — maintainers may suggest small changes.

## Code of conduct

Be kind and respectful. Harassment, hate speech and spam are not welcome here, in issues, pull requests or captions.

## Licence

By contributing, you agree that your contribution is licensed under the project's MIT Licence (see `LICENSE`).
