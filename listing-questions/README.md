<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Questions on Listings</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to store and display questions embedded in listings..


## 1. Prepare the Show page

Users should be able to read questions about a property. Signed-in users can post questions.

In `views/listings/show.ejs`, add this section below the favorites UI, inside `main`.

```html
<section class="questions">
    <h2>Questions</h2>
    <% if (foundListing.questions.length === 0) { %>
        <p>No questions yet.</p>
    <% } %>
    <% foundListing.questions.forEach((question) => { %>
        <article class="question">
            <p><%= question.text %></p>
            <% if (question.author) { %>
                <p>Asked by <%= question.author.username %></p>
            <% } else { %>
                <p>Asked by a former user</p>
            <% } %>
        </article>
    <% }) %>

    <% if (user) { %>
        <form class="form-card" action="/listings/<%= foundListing._id %>/questions" method="POST">
            <label for="text">Ask a question</label>
            <textarea id="text" name="text" rows="3" required></textarea>
            <button type="submit">Post Question</button>
        </form>
    <% } else { %>
        <p><a href="/auth/signin">Sign in</a> to ask a question.</p>
    <% } %>
</section>
```

Each question is an article with class `question`. The section has class `questions`. The form uses our familiar `form-card` style. Only signed-in users see the form.

Add the following to `public/style.css`.

```css
.questions {
    max-width: 720px;
    margin-top: 2rem;
}

.question {
    padding: 1rem;
    margin-bottom: 1rem;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 0.75rem;
}
```

Wait to refresh the Show page until the schema and controller are updated.

## 2. Create the Question schema

Open `models/listing.js`. Add the following **below the Mongoose import but above** the existing listing schema.

```javascript
const questionSchema = new mongoose.Schema({
    text: {
        type: String,
        required: true
    },
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User',
        required: true
    }
}, { timestamps: true })
```

Each question has a text field and an author that references a User.

In the existing listing schema, add this field after the favorites field:

```javascript
questions: [questionSchema]
```

Notice that we use a schema inside an array. We are not calling `mongoose.model('Question', ...)` because we do not want a separate Question collection. Mongoose creates an ID for each subdocument.

## 3. Create a question controller

Create `controllers/questions.js`.

```javascript
const Listing = require('../models/listing')

const create = async (req, res) => {
    const foundListing = await Listing.findById(req.params.listingId)
    if (!foundListing) {
        return res.status(404).render('error.ejs', { message: 'Listing not found.' })
    }

    const questionData = {}
    questionData.text = req.body.text
    questionData.author = req.session.user._id

    foundListing.questions.push(questionData)
    await foundListing.save()
    res.redirect(`/listings/${req.params.listingId}`)
}

module.exports = { create }
```

Let's follow the steps:
1. Find the parent Listing document from its ID.
2. Stop if the listing does not exist.
3. Create a new question object from the form text and the session user's ID.
4. Push the question into the listing's `questions` array.
5. Save the parent document.
6. Redirect to the Show page.

We save the Listing, not a separate question model.

## 4. Add a route

In `server.js`, import your new controller beside the others:

```javascript
const questionsCtrl = require('./controllers/questions')
```

Add this route before the error middleware:

```javascript
app.post('/listings/:listingId/questions', isSignedIn, questionsCtrl.create)
```

The question belongs to a particular listing, so its URL contains the listing's ID. The middleware requires sign-in before a question can be saved.

## 5. Populate the question author

We already populate the listing owner in the Show controller. Update the query on the first line of `show` in `controllers/listings.js` to populate the authors too:

```javascript
const foundListing = await Listing.findById(req.params.listingId).populate('owner', 'username').populate('questions.author', 'username')
```

`questions.author` means the author field inside the questions array. Our EJS can now read `question.author.username`.

Keep the rest of the show controller, including the favorites logic, unchanged.

## 🎓 You Do: Test both relationships

- Sign in as Sara. Ask Fatima a question about her listing: "Is parking available?"
- Sign in as Fatima and read the question.
- Ask another question as a different user.
- Open the listing in Compass. Expand its `questions` array.
- Confirm the actual text is inside the Listing and that each author is an ObjectId.
- Sign out and check that the questions are still visible but the question form is hidden.

Delete a practice listing with a question as its owner. The embedded questions disappear with the Listing. The users still exist.

Commit your work.
