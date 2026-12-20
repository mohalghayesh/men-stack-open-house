<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 6 – Protect CRUD</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to restrict create, update, and delete actions to signed-in users..


Our CRUD routes work. But right now, a guest can change our data.

## 1. Update the UI

- Move the Add Listing link inside the `if (user)` block in the navbar.
- Wrap the entire `.actions` div on Show in an EJS condition that checks `user`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/partials/nav.ejs – replace the entire file, including the loading paragraph</strong></p>
<pre><code class="language-html">&lt;nav&gt;
    &lt;a class="brand" href="/"&gt;
        &lt;svg class="logo" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" aria-hidden="true"&gt;&lt;path d="M3 11 12 3l9 8v10h-6v-7H9v7H3z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/&gt;&lt;/svg&gt;
        Open House
    &lt;/a&gt;
    &lt;div class="nav-links"&gt;
        &lt;a href="/listings"&gt;Listings&lt;/a&gt;
        &lt;% if (user) { %&gt;
            &lt;a href="/listings/new"&gt;Add Listing&lt;/a&gt;
            &lt;a href="/dashboard"&gt;Dashboard&lt;/a&gt;
            &lt;form action="/auth/signout?_method=DELETE" method="POST"&gt;
                &lt;button type="submit"&gt;Sign Out&lt;/button&gt;
            &lt;/form&gt;
        &lt;% } else { %&gt;
            &lt;a href="/auth/signup"&gt;Sign Up&lt;/a&gt;
            &lt;a href="/auth/signin"&gt;Sign In&lt;/a&gt;
        &lt;% } %&gt;
    &lt;/div&gt;
&lt;/nav&gt;
&lt;p id="loading" role="status" hidden&gt;&lt;span class="spinner"&gt;&lt;/span&gt; Working...&lt;/p&gt;</code></pre>

<p><strong>views/listings/show.ejs – replace the actions div</strong></p>
<pre><code class="language-html">&lt;% if (user) { %&gt;
    &lt;div class="actions"&gt;
        &lt;a class="button" href="/listings/&lt;%= foundListing._id %&gt;/edit"&gt;Edit Listing&lt;/a&gt;
        &lt;form action="/listings/&lt;%= foundListing._id %&gt;?_method=DELETE" method="POST"&gt;
            &lt;button class="delete-button" type="submit"&gt;Delete Listing&lt;/button&gt;
        &lt;/form&gt;
    &lt;/div&gt;
&lt;% } %&gt;</code></pre>

</details>

## 2. Protect the server routes

Hiding a button does not protect a route. Someone can still send an HTTP request.

Use the existing `isSignedIn` middleware in `server.js`. Protect all create, update, delete actions and their New/Edit pages. Keep the Index and Show routes public so visitors can browse properties.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>server.js – replace your seven listings routes with these</strong></p>
<pre><code class="language-javascript">app.get('/listings', listingsCtrl.index)
app.get('/listings/new', isSignedIn, listingsCtrl.showNewForm)
app.post('/listings', isSignedIn, listingsCtrl.create)
app.get('/listings/:listingId', listingsCtrl.show)
app.get('/listings/:listingId/edit', isSignedIn, listingsCtrl.edit)
app.put('/listings/:listingId', isSignedIn, listingsCtrl.update)
app.delete('/listings/:listingId', isSignedIn, listingsCtrl.deleteListing)</code></pre>

</details>

## 3. Test the complete CRUD feature

| As a guest | As a signed-in user |
| --- | --- |
| Browse all listings | Browse all listings |
| View a single listing | View a single listing |
| Cannot access New or Edit directly | Can open New and Edit |
| Cannot POST, PUT, or DELETE a listing | Can create, update, and delete |

Sign out and type `/listings/new` in the browser. You should be redirected to Sign In. Try opening a listing's Edit URL directly. If you use Postman, send a POST without a session cookie and confirm it redirects rather than creating a document.

Test the whole Create → Index → Show → Edit → Delete flow while signed in.

> We have authentication, but not ownership yet. Currently any signed-in user can edit any listing. We will fix that in the next lesson. Do not publish this temporary checkpoint as a live app.

```bash
git add .
git commit -m "Build listing CRUD and protect write routes"
```
