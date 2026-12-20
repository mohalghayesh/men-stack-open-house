<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 5 – Update and Delete</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to edit and delete a listing using its ID..


## 1. Build the Edit page

Create `views/listings/edit.ejs`. Use the New page as a reference.

- Keep the same input names, labels, types, and classes.
- Set each input's `value` to its current value from `foundListing`.
- Change the form's action to `/listings/<%= foundListing._id %>?_method=PUT`.
- Keep the form's method as POST.
- Add a Save Changes button.

In the Show page, add a `div` with class `actions` after the price and a link with class `button` to the Edit page.

Only after the UI is ready, create and export an `edit` controller that finds a listing and renders the Edit page. Add its GET route.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/edit.ejs</strong></p>
<pre><code class="language-html">&lt;%- include('../partials/head') %&gt;
&lt;body&gt;
    &lt;%- include('../partials/nav') %&gt;
    &lt;main&gt;
        &lt;h1&gt;Edit Listing&lt;/h1&gt;
        &lt;form class="form-card" action="/listings/&lt;%= foundListing._id %&gt;?_method=PUT" method="POST"&gt;
            &lt;label for="streetAddress"&gt;Street Address&lt;/label&gt;
            &lt;input id="streetAddress" name="streetAddress" type="text" value="&lt;%= foundListing.streetAddress %&gt;" required&gt;

            &lt;label for="city"&gt;City / Area&lt;/label&gt;
            &lt;input id="city" name="city" type="text" value="&lt;%= foundListing.city %&gt;" required&gt;

            &lt;label for="price"&gt;Price (BHD)&lt;/label&gt;
            &lt;input id="price" name="price" type="number" value="&lt;%= foundListing.price %&gt;" min="0" step="0.001" required&gt;

            &lt;label for="size"&gt;Size (m²)&lt;/label&gt;
            &lt;input id="size" name="size" type="number" value="&lt;%= foundListing.size %&gt;" min="1" step="1" required&gt;

            &lt;label for="image"&gt;Image URL (optional)&lt;/label&gt;
            &lt;input id="image" name="image" type="text" value="&lt;%= foundListing.image %&gt;" placeholder="https://images.pexels.com/..."&gt;

            &lt;button type="submit"&gt;Save Changes&lt;/button&gt;
        &lt;/form&gt;
    &lt;/main&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>

<p><strong>views/listings/show.ejs – add after price</strong></p>
<pre><code class="language-html">&lt;div class="actions"&gt;
    &lt;a class="button" href="/listings/&lt;%= foundListing._id %&gt;/edit"&gt;Edit Listing&lt;/a&gt;
&lt;/div&gt;</code></pre>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const edit = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.render('listings/edit.ejs', { foundListing })
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.get('/listings/:listingId/edit', listingsCtrl.edit)</code></pre>

</details>

**Check:** Click Edit Listing. The form should contain the existing data. Do not submit yet.

## 2. Save changes

Build an `update` controller. Find the listing first and handle a missing document. Then build `listingData` with the same five fields as Create.

- Use `findByIdAndUpdate()` with `req.params.listingId` and your data object.
- Pass `{ runValidators: true }` so Mongoose checks schema rules on updates.
- Redirect back to the Show page.
- Export the function and add its PUT route.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const update = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.findByIdAndUpdate(req.params.listingId, listingData, { runValidators: true })
    res.redirect(`/listings/${req.params.listingId}`)
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit, update }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.put('/listings/:listingId', listingsCtrl.update)</code></pre>

</details>

**Check:** Update a listing's price and size, remove its image URL, and save. Confirm all changes on the Show page and in Compass.

## 3. Add Delete

Inside `.actions` on the Show page, after the Edit link, add a POST form with a submit button of class `delete-button`.

The action should contain the listing ID and `?_method=DELETE`. The form does not need any inputs.

Then create and export `deleteListing` and add its DELETE route. Find the listing, handle a missing document, delete by its ID, and redirect to Index.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>views/listings/show.ejs – replace the actions div</strong></p>
<pre><code class="language-html">&lt;div class="actions"&gt;
    &lt;a class="button" href="/listings/&lt;%= foundListing._id %&gt;/edit"&gt;Edit Listing&lt;/a&gt;
    &lt;form action="/listings/&lt;%= foundListing._id %&gt;?_method=DELETE" method="POST"&gt;
        &lt;button class="delete-button" type="submit"&gt;Delete Listing&lt;/button&gt;
    &lt;/form&gt;
&lt;/div&gt;</code></pre>

<p><strong>controllers/listings.js – add function</strong></p>
<pre><code class="language-javascript">const deleteListing = async (req, res) =&gt; {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    await Listing.findByIdAndDelete(req.params.listingId)
    res.redirect('/listings')
}</code></pre>

<p><strong>controllers/listings.js – replace export</strong></p>
<pre><code class="language-javascript">module.exports = { index, showNewForm, create, show, edit, update, deleteListing }</code></pre>

<p><strong>server.js – add route</strong></p>
<pre><code class="language-javascript">app.delete('/listings/:listingId', listingsCtrl.deleteListing)</code></pre>

</details>

## 4. Style the action buttons

Append these rules for `.actions` and `.delete-button`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>public/style.css – append</strong></p>
<pre><code class="language-css">.actions {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-bottom: 1rem;
}

.delete-button {
    background: var(--danger);
    border-color: var(--danger);
}</code></pre>

</details>

**Check:** Delete a practice listing. Confirm that it disappears from the Index page and Compass. Keep at least two listings for the next section.
