# Getting Started

This page shows developers how to install `@selldone/translate` and load a language into a Vue 3 app with
`vue-i18n`. If you want to improve a translation instead, go to [Contributing Translations](Contributing-Translations).

## Prerequisites

- A Vue 3 app with [`vue-i18n`](https://vue-i18n.intlify.dev/) and a bundler that can import `.ts` files (for example Vite).
- Optional: [Selldone Components](https://github.com/selldone/components). Its components use these texts, and `global/en.ts` imports a helper from `@selldone/components-vue`, so install both in apps that use the `global` pack.

## 1. Install

```bash
npm install @selldone/translate
```
```bash
yarn add @selldone/translate
```

## 2. Create a language file

Combine the packs you need into one message object per language. This mirrors `lang/en.ts` in the
[Storefront](https://github.com/selldone/storefront):

```ts
// lang/en.ts
import global from "@selldone/translate/global/en";
import icons from "@selldone/translate/global/icons/ltr";
import countries from "@selldone/translate/global/countries/en";
import community from "@selldone/translate/global/community/en";
import pack from "@selldone/translate/shop/en";

export default {
  icons: icons,
  countries: countries,
  global: global,
  community: community,
  ...pack,
};
```

## 3. Create the i18n instance

```ts
import { createI18n } from "vue-i18n";
import en from "./lang/en";

export const i18n = createI18n({
  legacy: false,
  locale: "en",
  fallbackLocale: "en",
  messages: { en },
});
```

```javascript
app.use(i18n);
```

## 4. Use the texts

```vue
<template>
  <span>{{ $t("footer.privacy") }}</span>                     <!-- shop pack -->
  <span>{{ $t("product_info.return_in_days", { days: 30 }) }}</span>
</template>
```

`product_info.return_in_days` is `"{days} Days Return Warranty"` in `shop/en.ts`; `vue-i18n` replaces `{days}` with
the value you pass.

## Next steps

- [Using the npm Package](Using-the-npm-Package) — load languages on demand, RTL icons, shop overrides.
- [Translation Structure](Translation-Structure) — what each folder contains.
- [Storefront Translation](https://github.com/selldone/storefront/wiki/Storefront-Translation)
