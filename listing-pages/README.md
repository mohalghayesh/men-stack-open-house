<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 2 – Index and New Pages</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to build the index and new listing views, then connect their GET routes.


## 1. Create the Index page

### Create the View

Create `views/listings/index.ejs`.

- Include `../partials/head` and `../partials/nav`. Don't forget your opening and closing `body` tags, and closing `html` tag at the bottom.
- Add a `main` element with heading Property Listings and a temporary paragraph (it can say something like "Listings will go here").

### Render it with a Controller

- Add an `index` controller that renders the file.
- Export the function and add its GET route in `server.js`. (Remember our [Route Chart](../listing-model/#3-keep-this-route-chart-nearby))
- Add a Listings link inside `.nav-links` in the navbar, above the user condition so that anyone can see it, whether they are signed in or out.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/index.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Property Listings&lt;/h1&gt;
        &lt;p&gt;Listings will appear here.&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const index = (req, res) =&gt; {
    res.render('listings/index.ejs')
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.get('/listings', listingsCtrl.index)</code></pre>

<p><strong>views/partials/nav.ejs – inside .nav-links, before the if block</strong></p>
<pre><code class="language-html">&lt;a href="/listings"&gt;Listings&lt;/a&gt;</code></pre>

</details>
<br>

**Check:** Click Listings. You should see the heading.

## 2. Create the New page

### Create the View

Create `views/listings/new.ejs`. Use the same page structure.

Build a form with action `/listings`, method POST, and these inputs:

| Label | Name and id | Type | Extra attributes |
| --- | --- | --- | --- |
| Street Address | `streetAddress` | text | required |
| City / Area | `city` | text | required |
| Price (BHD) | `price` | number | min="0" step="0.001" required |
| Size (m²) | `size` | number | min="1" step="1" required |
| Image URL (optional) | `image` | url | optional |

We can use a number input for price and size. `step="0.001"` allows three decimal places for BHD. We chose whole square meters for size.

Add a label for each input and a Create Listing submit button.

### Render it with a Controller

Create and export `showNewForm`; add its GET route. 

Put the Add Listing link in the navbar for now for everyone; we will move it inside the signed-in condition later.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/new.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;New Listing&lt;/h1&gt;
        &lt;form class="form-card" action="/listings" method="POST"&gt;
            &lt;label for="streetAddress"&gt;Street Address&lt;/label&gt;
            &lt;input id="streetAddress" name="streetAddress" type="text" required&gt;

            &lt;label for="city"&gt;City / Area&lt;/label&gt;
            &lt;input id="city" name="city" type="text" required&gt;

            &lt;label for="price"&gt;Price (BHD)&lt;/label&gt;
            &lt;input id="price" name="price" type="number" min="0" step="0.001" required&gt;

            &lt;label for="size"&gt;Size (m²)&lt;/label&gt;
            &lt;input id="size" name="size" type="number" min="1" step="1" required&gt;

            &lt;label for="image"&gt;Image URL (optional)&lt;/label&gt;
            &lt;input id="image" name="image" type="text" placeholder="https://images.pexels.com/..."&gt;

            &lt;button type="submit"&gt;Create Listing&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const showNewForm = (req, res) =&gt; {
    res.render('listings/new.ejs')
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm }</code></pre>

<p><strong>server.js – after GET /listings</strong></p>
<pre><code class="language-javascript">app.get('/listings/new', listingsCtrl.showNewForm)</code></pre>

<p><strong>views/partials/nav.ejs – after the Listings link</strong></p>
<pre><code class="language-html">&lt;a href="/listings/new"&gt;Add Listing&lt;/a&gt;</code></pre>

</details>

<br>

**Check:** Click Add Listing. Make sure the form displays and you can enter a price with decimals. Do not submit yet; we have not made the POST route.
