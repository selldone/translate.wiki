# Contributing Translations

Selldone is translated by community volunteers, and every correction helps merchants and shoppers in your language.
You do not need to be a developer to contribute. This page explains the three ways to submit a change and walks you
through a pull request on GitHub, step by step.

**English** is the original language of Selldone. Always compare your language with the English file.

## Three ways to submit a change

1. **Add a change request here** — open a pull request with the corrected file (recommended, steps below).
2. **Send it to us** — send the original and the corrected versions to [@SelldoneInc](https://x.com/SelldoneInc) on X (Twitter) or to [lang@selldone.com](mailto:lang@selldone.com).
3. **Create an issue** — open a [new issue](https://github.com/selldone/translate/issues) with the language, the file, the key (if you know it), the current text and your suggestion.

## Pull request, step by step (in the browser)

1. **Find the text.** Search for the English sentence in the repository (press <kbd>/</kbd> on GitHub, or use the search box). It is usually in `shop/en.ts` (storefront), `dashboard/en.ts` (merchant dashboard), `global/en.ts` (shared) or `backend/lang/en/*.php` (emails, invoices, errors). Note the key, for example `footer.privacy`.
2. **Open your language file.** Same folder, your language code: for example `shop/de.ts` or `backend/lang/de/emails.php`.
3. **Edit.** Click the pencil icon. GitHub creates a fork for you. Change only the text values. Keep keys, quotes, commas and placeholders exactly as they are (see [Translator Rules](Translator-Rules)).
4. **Describe the change.** In the commit message, write the language and what you fixed, for example `de: fix wording of checkout buttons`.
5. **Propose the change.** Choose *Create a new branch* and click **Propose changes**, then **Create pull request**.
6. **Review.** Maintainers may ask questions or suggest edits. Once approved, your change is merged and released with the next version of `@selldone/translate`.

## Pull request with Git (for developers)

```bash
git clone https://github.com/<your-user>/translate.git
cd translate
git checkout -b de-checkout-wording
# edit shop/de.ts
git commit -am "de: fix wording of checkout buttons"
git push origin de-checkout-wording
```

Then open a pull request against `selldone/translate`. If ESLint is available, run `npm run lint` first to catch syntax
errors in the TypeScript files.

## Before you submit: checklist

- [ ] Only values changed; no keys were renamed, removed or reordered.
- [ ] Every `{placeholder}` and `:placeholder` is identical to English.
- [ ] HTML tags, URLs, emojis and `\n` are preserved.
- [ ] Quotes and commas are still valid TypeScript or PHP.
- [ ] The text reads naturally for a native speaker and fits a button or label.

## Adding missing keys

If a key exists in English but not in your language file, add it **in the same place** (same parent object, same
order) and translate the value. Do not delete keys that exist only in your language; mention them in the pull request
instead.

## Only want to change wording for your own shop?

You do not need a pull request. Merchants can override the `global` and `shop` texts for their own shop with the
language override tool in the Selldone dashboard; the Storefront merges these overrides at runtime. Use this repository
for corrections that should help every shop.

## Code of Conduct

Be respectful and constructive. All contributors follow the
[Selldone Code of Conduct](https://github.com/selldone/.github/blob/main/CODE_OF_CONDUCT.md). General contribution
rules are in the [Contributing guide](https://github.com/selldone/.github/blob/main/CONTRIBUTING.md).

## Next steps

- [Translator Rules](Translator-Rules)
- [Translation Structure](Translation-Structure)
- [FAQ](FAQ)
