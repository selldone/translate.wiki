# Selldone Translate

![Selldone Translate](https://raw.githubusercontent.com/selldone/translate/main/_docs/images/banner-translate.jpg)

**Selldone Translate** (`@selldone/translate`) contains the translation files of [Selldone®](https://selldone.com)
Business OS in about 100 languages: the merchant **Dashboard**, the **Shop** (storefront and customer panel), the
**Backend** (emails, invoices, server messages and errors), and shared packs such as colors, countries, community
texts and icons. It is maintained by community volunteers, and English is the reference language for every file.

## Start here

- **Translators:** read [Contributing Translations](Contributing-Translations) and the [Translator Rules](Translator-Rules).
- **Developers:** read [Getting Started](Getting-Started) and [Using the npm Package](Using-the-npm-Package).
- **Everyone:** see how the files are organized in [Translation Structure](Translation-Structure).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Install the package and load a language in a Vue app |
| [Translation Structure](Translation-Structure) | What lives in `dashboard/`, `shop/`, `backend/`, `global/` and `service/` |
| [Contributing Translations](Contributing-Translations) | Submit a correction or a new translation, step by step |
| [Translator Rules](Translator-Rules) | Variables, HTML, structure and style rules |
| [Using the npm Package](Using-the-npm-Package) | vue-i18n setup, on-demand loading, RTL icons, shop overrides |
| [FAQ](FAQ) | Common questions |

## The golden rule

Variables such as **`:variable_name`** and **`{variable_name}`** must stay exactly as they are in English. They are
replaced with real values (names, amounts, dates) when the text is shown.

```
Wrong:  "deposit-title" => "Dipòsit :import :moneda al compte :account_from.",
Valid:  "deposit-title" => "Dipòsit :amount :currency al compte :account_from.",
```

## Where it fits

The [Storefront](https://github.com/selldone/storefront) imports the `shop`, `global`, `community`, `countries` and
`icons` packs. [Components](https://github.com/selldone/components) depends on this package for its texts, and the
Selldone backend uses the PHP files in `backend/lang/`.

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Documentation |
|---|---|
| [Storefront](https://github.com/selldone/storefront) | [Storefront Translation](https://github.com/selldone/storefront/wiki/Storefront-Translation) |
| [Components](https://github.com/selldone/components) | [Components wiki](https://github.com/selldone/components/wiki) |
| [Page Builder](https://github.com/selldone/pagebuilder) | [Page Builder wiki](https://github.com/selldone/pagebuilder/wiki) |
| [Storefront SDK](https://github.com/selldone/storefront-sdk) | [Storefront SDK wiki](https://github.com/selldone/storefront-sdk/wiki) |
| [Core](https://github.com/selldone/core) | [Core wiki](https://github.com/selldone/core/wiki) |

## Next steps

- [Contributing Translations](Contributing-Translations)
- [Getting Started](Getting-Started)
- [Repository README](https://github.com/selldone/translate#readme)
- [All Selldone repositories](https://github.com/selldone)
