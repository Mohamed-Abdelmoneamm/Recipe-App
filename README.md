# Recipe App

![Nuxt 4](https://img.shields.io/badge/Nuxt_4-184F44?style=flat&logo=nuxt&logoColor=00DC82)
![Vue 3](https://img.shields.io/badge/Vue_3-184F44?style=flat&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-263447?style=flat&logo=typescript&logoColor=69AEFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-263447?style=flat&logo=tailwindcss&logoColor=38BDF8)

When I’m deciding what to cook, I usually want two answers first. How long will it take, and do I have the ingredients?

The recipe cards show cooking time and ratings. Open a recipe for the ingredient list and instructions. The data comes from [DummyJSON](https://dummyjson.com/recipes).

## How it works

- [The home page](pages/index.vue) loads the recipe collection.
- [The recipe page](pages/recipes/%5Bid%5D.vue) uses the ID in the URL to fetch one dish.
- [Recipe types](types/type.ts) describe the data used by the views.

## Run locally

```sh
npm install
npm run dev
```

Use `npm run build` for a production build. Preview the build with `npm run preview`.
