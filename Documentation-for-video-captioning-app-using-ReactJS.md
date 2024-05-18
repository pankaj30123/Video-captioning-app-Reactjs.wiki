# step 1: 
        npm create vite@latest 
  # step 2:
###  (a) select React 
###           (b) select javascript
###           (c) rename project name 
###           (d) Navigate into the Project Directory
               cd project-name
###  (e)       Install Dependencies: Install the required dependencies:
          npm install
# Step 3:  (a) Install and Configure Tailwind CSS 
          npm install -D tailwindcss postcss autoprefixer
          npx tailwindcss init -p 
###        (b) Open tailwind.config.js and set the content
 ```javascript
/** @type {import('tailwindcss').Config} /
module.exports = {
content: [
"./index.html",
"./src/**/.{js,ts,jsx,tsx}",
],
theme: {
extend: {},
},
plugins: [],
}
```

### (f) Add Tailwind Directives to Your CSS
###     Create a CSS file (e.g., src/index.css)
 ###  /* src/index.css */

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```



 


 
