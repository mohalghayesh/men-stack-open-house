<h1>
  <span class="headline">Open House</span>
  <span class="subhead">🎓 You Do: 1 – Listing Model</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create the Listing model and prepare the MVC files..


This is the start of our CRUD practice activity. Complete each section in order. Try the tasks yourself before opening the solution. We will add relationships after the CRUD practice.

## 1. Make the Listing Model

Create `models/listing.js`

When building your `Listing` model, use the `User` model as a guide.

In the `Listing` model:
- Require Mongoose.
- Build the schema with the fields below.
- Add timestamps.
- Create and export `Listing`.

Our database needs to store:

| Field | Type | Rules |
| --- | --- | --- |
| `price` | Number | required, min 0 |
| `streetAddress` | String | required |
| `city` | String | required |
| `size` | Number | required, min 1 |
| `image` | String | optional, default `'/images/property-placeholder.svg'` |

A **Number** type stores values as numbers so we can calculate with them later.

HTML forms send values as strings, including number inputs. 

Mongoose casts number strings to real Numbers when saving in the database. The `min` rule prevents numbers that are too small from being saved in the database (for example you should not be able to save a negative price). 

The image is just a string URL for now. We are not uploading image files.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>models/listing.js</strong></p>
<pre><code class="language-javascript">const mongoose = require('mongoose')

const listingSchema = new mongoose.Schema({
    price: {
        type: Number,
        required: true,
        min: 0
    },
    streetAddress: {
        type: String,
        required: true
    },
    city: {
        type: String,
        required: true
    },
    size: {
        type: Number,
        required: true,
        min: 1
    },
    image: {
        type: String,
        default: '/images/property-placeholder.svg'
    }
}, { timestamps: true })

const Listing = mongoose.model('Listing', listingSchema)

module.exports = Listing</code></pre>

</details>

## 2. Prepare the controller

Create a `controllers/listings.js` file.

- Imoprt the `Listing` model at the top of the file (see the auth controller for reference).
- Add an export line with just an empty object for now at the bottom of the file.
- Import the controller in `server.js` near `authCtrl`.  Call it `listingCtrl`.

<details>
<summary><strong>💡 View solution</strong></summary>

<p><strong>controllers/listings.js</strong></p>
<pre><code class="language-javascript">const Listing = require('../models/listing')

module.exports = {}</code></pre>

<p><strong>server.js – add near the auth controller import</strong></p>
<pre><code class="language-javascript">const listingsCtrl = require('./controllers/listings')</code></pre>

</details>

## 3. Keep this route chart nearby
Create a `views/listings/` folder.  We'll add a file to it in the next section.

| Page / action | Method | URL | Controller function |
| --- | --- | --- | --- |
| View all | GET | `/listings` | `index` |
| New form | GET | `/listings/new` | `showNewForm` |
| Create | POST | `/listings` | `create` |
| Show one | GET | `/listings/:listingId` | `show` |
| Edit form | GET | `/listings/:listingId/edit` | `edit` |
| Update | PUT | `/listings/:listingId` | `update` |
| Delete | DELETE | `/listings/:listingId` | `deleteListing` |

For each feature: **create the UI → add the controller and route → connect data → test**.