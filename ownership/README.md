<h1>
  <span class="headline">Open House</span>
  <span class="subhead">ERDs and Ownership</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to draw an ERD and connect listings to their owners using referenced data..


## 1. What is an ERD?

An **Entity-Relationship Diagram (ERD)** is a picture of your data. It shows the types of data you store, their fields, and how the data is connected.

An **entity** represents something we store information about. We have two entities: User and Listing.

![ERD before relationships: User and Listing are separate](../assets/erd-entities.png)

We get an `_id` automatically when we save a MongoDB document. The `_id` uniquely identifies one document in its collection. The diagram shows our main fields (timestamps are omitted for clarity).

If you know SQL, an entity is similar to a table, and an ERD may show primary keys, foreign keys, and relationships. MongoDB uses collections and documents. We can still use ERDs to plan our data.

## 2. Why reference instead of copying?

Fatima creates two property listings. Both should belong to her account.

Imagine we copied Fatima's username into every listing. If she updates her username, we would have to update every listing. We should never copy her password into listings!

Instead, we store a reference to her User document by saving its `_id`.

![ERD one-to-many relationship from User to Listing](../assets/erd-ownership.png)

This is a **one-to-many relationship**:
- One User can own zero, one, or many Listings.
- Each new Listing belongs to exactly one User.

The arrow-like reference in our field labels means the ID points to a User document. In the diagram, `1` means exactly one and `0..*` means zero or more.

If you have used SQL, `owner` is similar to a foreign key. But MongoDB does not automatically check that a referenced User exists or cascade changes/deletions, so our application must manage those rules.

## 3. Add the owner reference

In `models/listing.js`, add this field to the existing listing schema. Remember the comma after the previous field.

```javascript
owner: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    }
```

- `mongoose.Schema.Types.ObjectId` stores the same type of ID MongoDB uses for its documents.
- `ref: 'User'` tells Mongoose which model to look up when we populate the field.
- `required: true` makes sure a new listing has an owner.

> Why do we put the reference on the Listing rather than an array of listing IDs on User? A listing has exactly one owner. Storing that ID on the listing means we can find all listings for a user without maintaining a second list of IDs. Other choices are possible, but we prefer this simple single source of truth.

## 4. Prepare the Show page

The Show page should indicate who listed the property, and display a badge when it belongs to the signed-in user.

In `views/listings/show.ejs`, add after the price:

```html
<% if (foundListing.owner) { %>
    <p>Listed by <%= foundListing.owner.username %></p>
<% } else { %>
    <p>Owner not assigned</p>
<% } %>
<% if (user && foundListing.owner && foundListing.owner._id.equals(user._id)) { %>
    <p><span class="badge">Your listing</span></p>
<% } %>
```

Replace the existing outer condition around the edit/delete actions with:

```html
<% if (user && foundListing.owner && foundListing.owner._id.equals(user._id)) { %>
```

Leave the contents of the actions div and closing EJS tag unchanged.

Append this badge style to `public/style.css`:

```css
.badge {
    display: inline-block;
    padding: 0.25rem 0.75rem;
    border-radius: 1rem;
    background: var(--success);
    color: var(--text);
    font-size: 0.875rem;
    font-weight: 600;
}
```

The badge has a light background and dark text so it is easy to read.

## 5. Set the owner when creating a listing

In the existing `create` function in `controllers/listings.js`, add one line before `Listing.create()`:

```javascript
listingData.owner = req.session.user._id
```

The user is signed in because this route uses `isSignedIn`. We get the current user's ID from the session, **not a form input**. A visitor cannot choose which account owns their listing by changing a request.

We do not add owner to the `update` function. The original owner should not change when a listing is edited.

## 6. Use populate to display the owner's username

We stored an ID, not the entire user document. Update the first line of the existing `show` controller:

```javascript
const foundListing = await Listing.findById(req.params.listingId).populate('owner', 'username')
```

Before `populate()`, `foundListing.owner` is an ObjectId. After `populate()`, it is the matching User document (or null if a referenced User is missing). Mongoose resolves references for us.

We request only `username` (Mongoose also includes `_id` by default), not the password.

Now the Show view can use `foundListing.owner.username`. The actual Listing document in MongoDB still stores only the ID.

## 7. Add authorization checks

There is a difference between:

| Authentication | Authorization |
| --- | --- |
| Who are you? | Are you allowed to do this? |
| `isSignedIn` checks the session. | Our controller checks ownership. |

The new EJS condition hides Edit and Delete for other users. But it does not prevent them from sending a request directly.

Add the following check to **all three** controller functions `edit`, `update`, and `deleteListing`. Place it immediately after the existing `if (!foundListing)` check, before rendering or changing any data.

```javascript
if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }
```

ObjectIds are objects. `equals()` compares their ID values, even if the session contains a string version of the ID. We also check for an absent owner first.

If the user does not own the listing, return a 403 response with our error template. 403 means the request is forbidden. The `return` stops the rest of the controller.

The full update function should now look like this:

```javascript
const update = async (req, res) => {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    if (!foundListing.owner || !foundListing.owner.equals(req.session.user._id)) {
        return res.status(403).render('error.ejs', { message: 'Only the owner can do this.' })
    }
    const listingData = {}
    listingData.streetAddress = req.body.streetAddress
    listingData.city = req.body.city
    listingData.price = req.body.price
    listingData.size = req.body.size
    listingData.image = req.body.image || '/images/property-placeholder.svg'
    await Listing.findByIdAndUpdate(req.params.listingId, listingData, { runValidators: true })
    res.redirect(`/listings/${req.params.listingId}`)
}
```

## 8. What about listings from our CRUD practice?

They have no owner yet. A schema change does **not** automatically update existing documents.

- Old listings remain visible and show "Owner not assigned".
- They are read-only in the app until intentionally assigned to the correct user.
- Create new listings while signed in to test this feature.

If you want to keep a practice record and know exactly who created it, use Compass in your **Open House practice database**: copy that user's `_id` from the users collection and add an `owner` field of type **ObjectId** to the correct listing. Do not assign all records to whichever user happens to be signed in.

## 🎓 You Do: Verify ownership

1. Sign in as Fatima, and create a new listing.
2. Confirm Compass shows an `owner` ObjectId in that listing.
3. Confirm the Show page displays Fatima's username and Your listing badge.
4. Edit a field; confirm the owner does not change.
5. Create another account (for example, Sara). Open Fatima's listing.
6. Confirm Edit and Delete are not displayed. Type the Edit URL manually: the server should return the alert with a 403 status.
7. Sign in as Fatima and confirm you can still edit and delete your own listing.

Commit your work.
