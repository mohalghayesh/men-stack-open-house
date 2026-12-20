<h1>
  <span class="headline">Open House</span>
  <span class="subhead">Formatting Currency</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to format currency in the view while keeping prices numeric in MongoDB..


## 1. Why format prices?

Right now our views print values like BHD 175000. We want prices to be easier to read.

Store a price as a Number so we can sort, filter, and compare it. Format it only when we display it.

JavaScript has a built-in tool called `Intl.NumberFormat`. We do not need another npm package.

Try this code in the Node terminal or browser console:

```javascript
const formatter = new Intl.NumberFormat('en-BH', {
    style: 'currency',
    currency: 'BHD'
})

console.log(formatter.format(175000))
```

The locale controls the display format. `BHD` identifies Bahraini dinars and uses three fractional digits by default. Exact spacing may vary by runtime.

## 2. Format the Index price

Replace only the price paragraph inside the listing card, in `views/listings/index.ejs`:

```html
<p class="price"><%= new Intl.NumberFormat('en-BH', { style: 'currency', currency: 'BHD' }).format(listing.price) %></p>
```

## 3. Format the Show price

Replace only the price paragraph in `views/listings/show.ejs`:

```html
<p class="price"><%= new Intl.NumberFormat('en-BH', { style: 'currency', currency: 'BHD' }).format(foundListing.price) %></p>
```

We use the same format in both views. We leave the Edit form's value as a plain Number so the number input can still use it.

> Formatting is not the same as storing or rounding money. For a real financial application, precision and rounding rules need more planning. Here our listing values are simple display prices.

## 🎓 You Do: Final review

- Create a listing with a price containing three decimal places.
- Check that it displays consistently on the Index and Show pages.
- Check Compass: the price should still be a Number.
- Confirm the Edit form can still update the price.

Check the [References](../references/README.md) for more information.
