<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Favorites</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to model and implement a many-to-many relationship using an array of user IDs..


## 1. Update our ERD

One user can favorite many listings. One listing can be favorited by many users.

![ERD updated to show both ownership and favorites](../assets/erd-favorites.png)

This is a **many-to-many relationship**. A user may have zero or many favorites, and a listing may have zero or many users who favorited it.

Notice that ownership and favorites are two different relationships:
- `owner` is one User ID.
- `favoritedByUsers` is an array of User IDs.

In SQL, a common solution would be a separate join table with a user ID and a listing ID per row. MongoDB allows us to store these IDs in an array. We only store one side of the relationship, so we do not have to update two arrays every time someone favorites a property.

For a very popular app with large or unbounded favorites lists, a separate collection could be a better choice. For our small app, the array is a straightforward starting point.

## 2. Prepare the Favorites UI

In `views/listings/show.ejs`, add the following after the edit/delete actions. Do not refresh until we finish the next steps.

```html
<p><span class="badge"><%= foundListing.favoritedByUsers.length %> favorites</span></p>

<% if (user) { %>
    <% if (userHasFavorited) { %>
        <form action="/listings/<%= foundListing._id %>/favorites?_method=DELETE" method="POST">
            <button type="submit">Remove from Favorites</button>
        </form>
    <% } else { %>
        <form action="/listings/<%= foundListing._id %>/favorites" method="POST">
            <button type="submit">Add to Favorites</button>
        </form>
    <% } %>
<% } else { %>
    <p><a href="/auth/signin">Sign in</a> to favorite this listing.</p>
<% } %>
```

The page shows a count using the array's length. It uses `userHasFavorited` to choose which button to display. Each button submits a form.

We already have button and badge styles, so we can reuse them without writing new CSS.

The URL includes the **listing ID only**. We will get the user ID from the session, not from the URL.

## 3. Add a reference array

Add this field inside the existing Listing schema, after the owner field. Remember the comma.

```javascript
favoritedByUsers: [{
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    }]
```

An array can store multiple ObjectIds. Mongoose gives array fields an empty array by default.

## 4. Determine whether this user has favorited the listing

In `controllers/listings.js`, update the `show` function after the missing-listing check. We loop through the IDs and compare each with the current user's ID.

```javascript
let userHasFavorited = false
    if (req.session.user) {
        foundListing.favoritedByUsers.forEach((userId) => {
            if (userId.equals(req.session.user._id)) {
                userHasFavorited = true
            }
        })
    }
```

Then replace the render line with:

```javascript
res.render('listings/show.ejs', { foundListing, userHasFavorited })
```

For a guest, the boolean stays false. The view will ask the guest to sign in instead.

## 5. Create the Favorite action

Add this controller function in `controllers/listings.js`.

```javascript
const favorite = async (req, res) => {
    const foundListing = await Listing.findByIdAndUpdate(req.params.listingId, {
        $addToSet: { favoritedByUsers: req.session.user._id }
    })
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.redirect(`/listings/${req.params.listingId}`)
}
```

`$addToSet` is a MongoDB update operator. It adds a value to an array only if that value is not already there. This avoids adding the same user twice.

We do not need to pass `{ new: true }` because we only check whether the listing exists, then redirect.

Add `favorite` to the existing exports object, then add this route in `server.js` above error middleware:

```javascript
app.post('/listings/:listingId/favorites', isSignedIn, listingsCtrl.favorite)
```

## 6. Create the Unfavorite action

Add this controller function. It uses `$pull` to remove the matching ID from the array.

```javascript
const unfavorite = async (req, res) => {
    const foundListing = await Listing.findByIdAndUpdate(req.params.listingId, {
        $pull: { favoritedByUsers: req.session.user._id }
    })
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }
    res.redirect(`/listings/${req.params.listingId}`)
}
```

Add `unfavorite` to your exports, then add:

```javascript
app.delete('/listings/:listingId/favorites', isSignedIn, listingsCtrl.unfavorite)
```

Both routes use `isSignedIn`. Users can only add or remove their own ID because the controller reads the ID from the session.

## 🎓 You Do: Test both buttons

- As a guest, verify that you can see the count but cannot favorite.
- Favorite a listing as one user. The count increases, and the button changes.
- Remove it from favorites. The count decreases.
- Favorite the same listing with two accounts. The count becomes 2.
- In Compass, see that the array holds two distinct ObjectIds.
- If you resend a favorite POST, the same ID should not be added twice.

## 7. Show the favorites on Dashboard

Favorites are most useful when the user can find them again.

Update `views/dashboard.ejs` first. Replace the existing paragraph inside main with the section below.

```html
<h2>Favorite Listings</h2>
<% if (favoriteListings.length === 0) { %>
    <p>No favorites yet.</p>
<% } %>
<ul>
    <% favoriteListings.forEach((listing) => { %>
        <li><a href="/listings/<%= listing._id %>"><%= listing.streetAddress %>, <%= listing.city %></a></li>
    <% }) %>
</ul>
```

At the top of `controllers/auth.js`, add:

```javascript
const Listing = require('../models/listing')
```

Replace the existing `showDashboard` function. MongoDB can find documents whose array contains a given ID.

```javascript
const showDashboard = async (req, res) => {
    const favoriteListings = await Listing.find({ favoritedByUsers: req.session.user._id })
    res.render('dashboard.ejs', { favoriteListings })
}
```

The existing protected dashboard route stays unchanged.

**Check:** Favorite two listings. Open Dashboard and click one of the links. Remove it from your favorites and return to Dashboard. It should disappear from your list, but the listing itself should still exist.

Commit your work.
