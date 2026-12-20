<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 3 – Create and Read All</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to save new listings and display all listings with CSS cards.


## 1. Save a listing

Our New page is ready! Now add a `create` function in `controllers/listings.js`.

- Create a new object called `listingData`.
- Copy only the five listing fields from `req.body` into it.
- If the image is blank, use `/images/property-placeholder.svg`.
- Save the object with `Listing.create()`.
- Redirect to `/listings`.
- Export the new function.
- Add its POST route.

We use an explicit object so we decide which fields can be saved. This will help when we add owner and favorites.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const create = async (req, res) =&gt; {
    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.create(listingData)
    res.redirect('/listings')
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.post('/listings', listingsCtrl.create)</code></pre>

</details>

**Check:** Create at least three properties. Look for the documents in Compass. Open a document and verify that `price` and `size` are numbers. Try one listing with an empty image field.

Use your own data or [optional sample listings and Pexels image URLs](../references/sample-listings.md).

## 2. Display listing cards

Update the Index page first. Remove the temporary paragraph. Build a `div` with class `listings` containing one `article` with class `listing-card` for each listing.

Use EJS to display:
- An image with an alt attribute.
- The street address as a heading.
- City and size.
- Price inside a paragraph with class `price`.
- A link with class `button` pointing to the listing's Show page.
- An empty-state message if there are no listings.

Then replace the `index` controller so that it gets all listings from the database and passes `allListings` to the view.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/index.ejs – replace file</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Property Listings&lt;/h1&gt;
        &lt;% if (allListings.length === 0) { %&gt;
            &lt;p&gt;No listings yet.&lt;/p&gt;
        &lt;% } %&gt;

        &lt;div class="listings"&gt;
            &lt;% allListings.forEach((listing) =&gt; { %&gt;
                &lt;article class="listing-card"&gt;
                    &lt;img src="&lt;%= listing.image %&gt;" alt="Property at &lt;%= listing.streetAddress %&gt;"&gt;
                    &lt;h2&gt;&lt;%= listing.streetAddress %&gt;&lt;/h2&gt;
                    &lt;p&gt;&lt;%= listing.city %&gt; · &lt;%= listing.size %&gt; m²&lt;/p&gt;
                    &lt;p class="price"&gt;BHD &lt;%= listing.price %&gt;&lt;/p&gt;
                    &lt;a class="button" href="/listings/&lt;%= listing._id %&gt;"&gt;View Listing&lt;/a&gt;
                &lt;/article&gt;
            &lt;% }) %&gt;
        &lt;/div&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><strong>controllers/listings.js – replace index</strong></p>
<pre><code class="language-javascript">const index = async (req, res) =&gt; {
    const allListings = await Listing.find()
    res.render('listings/index.ejs', { allListings })
}</code></pre>

</details>

## 3. Style the listing cards

Append rules for `.listings`, `.listing-card`, `.listing-card img`, and `.price`.

- Use flexbox and wrap the cards onto new rows.
- Give each card a consistent width and padding.
- Make the cards use the same border and rounded corners as the forms.
- Give the images one height and use `object-fit: cover` to avoid stretching.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.listings {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.listing-card {
    width: 320px;
    max-width: 100%;
    padding: 1rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 0.75rem;
}

.listing-card img {
    display: block;
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 0.5rem;
    margin-bottom: 1rem;
}

.price {
    font-size: 1.25rem;
    font-weight: 700;
    color: var(--primary);
}</code></pre>

</details>

**Check:** Refresh Listings. You should see all your properties as cards. Make your browser narrower and confirm the cards wrap. The View Listing links will work after the next section.
