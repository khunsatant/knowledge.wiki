==Installation==
1. Initail Nuxt3 Project
 npx nuxi init <project-name>
 cd <project-name>

2. Install Nuxt dependency
 npm install
*If found error `Cannot find type definition file for 'node'.
 npm install --save-dev @types/node`
then restart VS Code

3. Install Tailwind CSS
Install tailwindcss and its peer dependencies via npm, and then run the init command to generate a tailwind.config.js file.
 npm install -D tailwindcss postcss autoprefixer
 npx tailwindcss init
*npm install -D or npm install --save-dev //short and full command

4. Add Tailwind to your PostCSS configuration
Add tailwindcss and autoprefixer to the postcss.plugins object in your nuxt.config.js file.
 // https://nuxt.com/docs/api/configuration/nuxt-config
 export default defineNuxtConfig({
  postcss: {
    plugins: {
      tailwindcss: {},
      autoprefixer: {},
    },
  },
 })

5. Configure your template paths
Add the paths to all of your template files in your tailwind.config.js file.
 /** @type {import('tailwindcss').Config} */
 module.exports = {
  content: [
    "./components/**/*.{js,vue,ts}",
    "./layouts/**/*.vue",
    "./pages/**/*.vue",
    "./plugins/**/*.{js,ts}",
    "./nuxt.config.{js,ts}",
    "./app.vue",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
 }

6. Add the Tailwind directives to your CSS
Create an ./assets/css/main.css file and add the @tailwind directives for each of Tailwind’s layers.
 @tailwind base;
 @tailwind components;
 @tailwind utilities;

7. Add the CSS file globally
Add your newly-created ./assets/css/main.css to the css array in your nuxt.config.js file.
 // https://nuxt.com/docs/api/configuration/nuxt-config
 export default defineNuxtConfig({
  css: ['~/assets/css/main.css'],
  postcss: {
    plugins: {
      tailwindcss: {},
      autoprefixer: {},
    },
  },
 })

8.Start your build process
Run your build process with npm run dev.
 npm run dev

9. Start using Tailwind in your project
Start using Tailwind’s utility classes to style your content. (app.vue)
 <template>
  <h1 class="text-3xl font-bold underline">
    Hello world!
  </h1>
 </template>

Reference: https://tailwindcss.com/docs/guides/nuxtjs#3