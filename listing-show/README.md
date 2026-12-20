<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 4 – Read One Listing</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to display a single property using its ID..


## 1. Build the Show page

Create `views/listings/show.ejs`.

- Include the shared partials and `main`.
- Display the details of `foundListing`: address, image, city, size, and price.
- Give the image class `property-image` and the price class `price`.

Add a show controller. Find a listing with `Listing.findById(req.params.listingId)`. If no listing is found, render the error page. Otherwise pass `foundListing` to the view.

Export `show` and add the route. Place the dynamic route **after** `/listings/new`, so Express does not mistake "new" for an ID.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;&lt;%= foundListing.streetAddress %&gt;&lt;/h1&gt;
        &lt;img class="property-image" src="&lt;%= foundListing.image %&gt;" alt="Property at &lt;%= foundListing.streetAddress %&gt;"&gt;
        &lt;p&gt;&lt;%= foundListing.city %&gt; · &lt;%= foundListing.size %&gt; m²&lt;/p&gt;
        &lt;p class="price"&gt;BHD &lt;%= foundListing.price %&gt;&lt;/p&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const show = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.render('listings/show.ejs', { foundListing })
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show }</code></pre>

<p><strong>server.js – add after /listings/new</strong></p>
<pre><code class="language-javascript">app.get('/listings/:listingId', listingsCtrl.show)</code></pre>

</details>

## 2. Style the Show image

Make `.property-image` larger than a card image while keeping its proportions.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>public/style.css – append only this rule</strong></p>
<pre><code class="language-css">.property-image {
    display: block;
    width: 100%;
    max-width: 720px;
    height: 320px;
    object-fit: cover;
    border-radius: 0.75rem;
    margin-bottom: 1rem;
}</code></pre>

</details>

**Check:** Click two different View Listing links. Confirm that each shows the correct listing. Try a valid-looking ID that is not in your database. You should see the error page.
