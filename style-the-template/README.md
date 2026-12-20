<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Style the Auth Template</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to style the existing authentication pages with a reusable design..


## Prepare the static files

We'll be adding a stylesheet and images to our application - let's create a public folder to hold them:

```bash
mkdir public
touch public/style.css
mkdir public/images
```

Save these provided files (Right click and save link as to download) - make sure you save or move them to `public/images/`:

- [favicon.svg](./assets/favicon.svg)
- [property-placeholder.svg](./assets/property-placeholder.svg)
- [logo.svg](./assets/logo.svg) (We will paste this SVG into our navbar to use as a logo - because it's an SVG we will be able to change the color with CSS.)



## Let's add the favicon

Update `views/partials/head.ejs` with a link to our favicon which is saved in our images folder:

```html
<link rel="icon" type="image/svg+xml" href="/images/favicon.svg">
```

Every page already includes this partial. Now all pages use the same CSS, Google Font, and favicon.

- The **favicon** is the small icon in a browser tab.
- We use DM Sans from Google Fonts. If the font cannot load, the browser uses a sans-serif font.

## Connect the CSS and font

Update `views/partials/head.ejs` with a link to our css file:

```html
<link rel="stylesheet" href="/style.css">
```

Add the following to `public/style.css`.

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap');

html {
    --primary: #005f73;
    --secondary: #001219;
    --accent: #ee9b00;
    --success: #94d2bd;
    --danger: #9b2226;
    --background: #f7f8f5;
    --surface: #ffffff;
    --text: #001219;
    --border: #d4ded9;
    --gradient: linear-gradient(120deg, var(--primary), var(--secondary));
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: var(--background);
    color: var(--text);
    font-family: "DM Sans", sans-serif;
}

main {
    width: 90vw;
    margin: 2rem auto;
}

a {
    color: var(--primary);
}

a:hover {
    text-decoration: underline;
}

img {
    max-width: 90vw;
}
```

- The palette is stored in one place. Change a variable once and every rule that uses it changes.
- `--gradient` uses two color variables. We use `background` instead of a property that only accepts solid colors.
- `box-sizing: border-box` keeps padding and borders inside an element's width.
- `main` has a centered width and a maximum width so text stays readable.
- Headings and paragraphs use consistent margins.

### Choose your theme

These are optional starting points. Change the values, not the names. Keep light text on dark buttons and dark text on light surfaces. Check out [coolors.co](https://coolors.co/palettes/trending) for more palette inspo.

| Theme | Primary | Secondary | Accent | Success |
| --- | --- | --- | --- | --- |
| Teal & Gold | `#005f73` | `#001219` | `#ee9b00` | `#94d2bd` |
| Terracotta | `#9b2226` | `#542521` | `#e9d8a6` | `#f0dfbe` |
| Navy | `#264653` | `#142c38` | `#f4a261` | `#b8dfd8` |
| Olive | `#3c573b` | `#233524` | `#e9c46a` | `#d8e7c7` |
| Pastel | `#ffcad4` | `#f4acb7` | `#9d8189` | `#d8e2dc` |

## Create the navbar partial

Create `views/partials/nav.ejs`.

```html
<nav>
    <a class="brand" href="/">
        <svg class="logo" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" aria-hidden="true"><path d="M3 11 12 3l9 8v10h-6v-7H9v7H3z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/></svg>
        Open House
    </a>
    <div class="nav-links">
        <% if (user) { %>
            <a href="/dashboard">Dashboard</a>
            <form action="/auth/signout?_method=DELETE" method="POST">
                <button type="submit">Sign Out</button>
            </form>
        <% } else { %>
            <a href="/auth/signup">Sign Up</a>
            <a href="/auth/signin">Sign In</a>
        <% } %>
    </div>
</nav>
```

The SVG is an image drawn with code. You do not need to memorize its path. It uses `stroke="currentColor"`, so the line color follows the CSS `color` of the SVG. Set `.logo` to any palette variable you like. The favicon is a separate file; edit its fill/stroke colors if you want to match it too.

The session middleware already makes `user` available in our views. We use it to show different links to guests and signed-in users.

Append these rules to `public/style.css`.

```css

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
    background: var(--gradient);
    color: var(--surface);
}

nav a {
    color: var(--surface);
    text-decoration: none;
}

.brand, .nav-links {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.brand {
    font-size: 1.25rem;
    font-weight: 700;
    gap: 0.5rem;
}

.logo {
    width: 2rem;
    height: 2rem;
    color: var(--accent);
}
```

We use flexbox to keep the brand and navigation links aligned. 

## Update our existing pages

Add the nav partial to each of our existing pages.  Also wrap the content of each page in a `<main>` tag - here's home.ejs as an example:

### `views/home.ejs`

```html
<%- include('./partials/head') %>
<body>
    <%- include('./partials/nav') %>
    <main>
        <% if (user) { %>
            <h1>Welcome, <%= user.username %>!</h1>
        <% } else { %>
            <h1>Welcome to Open House!</h1>
        <% } %>
        <p>Find your next home.</p>
    </main>
</body>
</html>
```

- `views/dashboard.ejs`
- `views/auth/sign-in.ejs`
- `views/auth/sign-up.ejs`


## Style forms and buttons

Append to `public/style.css`.

```css
form {
    padding: 1.5rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 0.5rem;
}

input, textarea {
    width: 100%;
    padding: 0.75rem;
    margin-bottom: 1rem;
    border: 1px solid var(--border);
    border-radius: 0.5rem;
    color: var(--text);
}

button {
    padding: 0.75rem 1rem;
    background: var(--primary);
    color: var(--surface);
    border: 1px solid var(--primary);
    border-radius: 0.5rem;
    font-weight: 600;
    cursor: pointer;
}

button:hover{
    background: var(--secondary);
    color: var(--surface);
}

button:focus, a:focus, input:focus, textarea:focus {
    outline: 3px solid var(--accent);
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

nav button {
    background: var(--surface);
    color: var(--primary);
}

nav form {
    padding: 0;
    background: transparent;
}
```

We now have reusable styling for all of our forms.

Focus outlines help keyboard users see which element is selected. Hover styles help users see what they can click.

## Give errors a consistent appearance

Create `views/error.ejs`:

```html
<%- include('./partials/head') %>
<body>
    <%- include('./partials/nav') %>
    <main>
        <h1>Something went wrong</h1>
        <p class="alert" role="alert"><%= message %></p>
        <a href="/">Return home</a>
    </main>
</body>
</html>
```

Append to the CSS:

```css
.alert {
    padding: 1rem;
    border: 1px solid var(--danger);
    border-radius: 0.5rem;
    background: var(--surface);
    color: var(--danger);
}
```

In `controllers/auth.js`, replace the existing plain-text error responses with the following lines **inside their existing if blocks**. Keep the rest of the functions unchanged.

- Instead of sending "Username already taken", use:

```javascript
return res.render('error.ejs', { message: 'Username already taken.' })
```
- Instead of sending "Password and Confirm Password must match", use:

```javascript
return res.render('error.ejs', { message: 'Passwords must match.' })
```
- Instead of sending "Login failed. Please try again.", use:

```javascript
return res.render('error.ejs', { message: 'Login failed. Please try again.' })
```

The last message appears twice in the sign-in function. Replace both.

An alert gives users a clear explanation instead of plain text.

<!-- Add the following after all routes in `server.js`, before the Server Listening section. Future routes must be above this code.

```javascript
// Keep this after all routes.
app.use((req, res) => {
    res.status(404).render('error.ejs', { message: 'Page not found.' })
})

app.use((err, req, res, next) => {
    console.log(err)
    if (err.name === 'ValidationError' || err.name === 'CastError') {
        return res.status(400).render('error.ejs', { message: 'Please check your listing or form details.' })
    }
    res.status(500).render('error.ejs', { message: 'Please try again later.' })
})
```

This is a provided error-handling pattern. The first function runs when no route matched. The four-parameter function is Express error middleware: it runs if a route throws an error (Express 5 also passes rejected async route functions to it). We log the real error for developers, but show a friendly message to users. We will reuse this error page in the rest of the lesson. -->

<!-- ## 7. Add a simple loading indicator

A spinner tells a user that a form was submitted and a response is on the way. This is not a progress bar or a timer.

Add the following **after** the closing `</nav>` in `views/partials/nav.ejs`.

```html
<p id="loading" role="status" hidden><span class="spinner"></span> Working...</p>
```

Append these rules to `public/style.css`. We used keyframes in Unit 1: here we rotate a bordered circle.

```css
#loading {
    width: 90%;
    max-width: 1100px;
    margin: 1rem auto;
    color: var(--primary);
}

.spinner {
    display: inline-block;
    width: 1rem;
    height: 1rem;
    border: 3px solid var(--border);
    border-top: 3px solid var(--primary);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}
```

Create `public/app.js`:

```javascript
const loadingElement = document.querySelector('#loading')
const formElements = document.querySelectorAll('form')

formElements.forEach((formElement) => {
    formElement.addEventListener('submit', () => {
        loadingElement.hidden = false
    })
})

// Hide the loader if the browser returns to this page.
window.addEventListener('pageshow', () => {
    loadingElement.hidden = true
})
```

Add this line inside the head partial, just before `</head>`:

```html
<script src="/app.js" defer></script>
```

The JavaScript listens for the submit event on each form. It removes the hidden state from the loading message. The browser still sends the form normally. The next page starts with a hidden loader. The pageshow event also hides it if you return using Back.

> Fast local requests may finish before you can see the spinner. To inspect its appearance, temporarily remove `hidden` from the paragraph, then put it back. Do not add an artificial wait to the server. -->

## Test your theme

- Choose a palette. Change `--primary`, `--secondary` and `--accent`.
- Visit Home, Sign Up, Sign In, and Dashboard.
- Try a wrong password. Confirm the alert appears.
- Use the Tab key to check focus outlines.
- Make the browser narrow and check the navbar wraps without overflowing.
- Confirm the favicon and SVG logo appear.
- Sign out and confirm the navbar changes.

Commit your work. We will reuse these styles on the listing pages.
