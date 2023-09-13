## Installation
### Create react app project folder and Install reactjs
```
$cd mern-blog
$npx create-react-app client
```
### Important files
```
public
    manifest.json - mobile
src
    App.css - root css file
    App.js - root js file
```
### [Tailwind css installation](https://tailwindcss.com/docs/guides/create-react-app)
```
$cd mern-blog/client
$npm install -D tailwindcss
$npx tailwindcss init
```
### Copy inside
mern-blog/tailwind.config.js
```
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```
src/index.css
```
@tailwind base;
@tailwind components;
@tailwind utilities;
```
### Start using Tailwind Css classes
App.js
```
export default function App() {
  return (
    <h1 className="text-3xl font-bold underline">
      Hello world!
    </h1>
  )
}
```
