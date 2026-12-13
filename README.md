# Somewhere

Meet people on your flight, at your airport or in the same city.

This repo holds the built web app, served by GitHub Pages at
https://francescagaroni-create.github.io/somewhere/

The source code lives in the Expo project (somewhere-app). To update the site:
`npx expo export -p web --output-dir dist`, copy `dist/index.html` to `dist/404.html`,
add an empty `.nojekyll`, and replace this repo's files with `dist/`.

Only the Supabase publishable key is in this code, which is meant to be public.
Moodboard photos are placeholders and must be replaced with licensed or original photos before a public launch.
