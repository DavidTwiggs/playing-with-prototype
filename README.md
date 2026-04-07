# David Twiggs - First prototype using NHS Prototype kit

This is a simple demo of selected Find-A-Service pages using the NHS Prototype kit. It is not intended to be a full implementation of the NHS website, but rather a demonstration of how to use the Prototype kit to create a simple website.

It has been built and run locally on my laptop.

## A-Z of finders

The first page you should visit is the Services A-Z page.

http://localhost:3000/a-z

This is a simple demo of the A-Z of finders. It was built by copying the HTML of the live A-Z page and pasting it into a nearly blank page.

Note that I *have not* removed some of the un-needed settings an markup. However I have made other changes:

* I have removed all the _empty letters_ from the A-Z e.g. I, J, K, etc. as these have no finders. _Does this make the A-Z less sparse?_
* I have changed the URL of all the finders to point to the live version of these finders, so all links work.
* The exception is the Dentist finder, which I have changed to point to a local working prototype version of the dentist finder page. This is because I wanted to show how to use the Prototype kit to create a simple page with a search form and results.

## Find a Dentist

The Dentist finder page started as a copy of the real finder HTML, but I have converted it to use Nunjacks macro syntax.

http://localhost:3000/find-a-dentist

* I've removed the _Use your location_ button and related functionality.
* You can type anything (including nothing) into the search box, there's no validation and no max-length.
* Clicking *Search* will take you to the (mostly) working prototype of the find-a-dentist results page.

## Find a Dentist results page

This is an approximation of the results page and note its URL.

http://localhost:3000/find-a-dentist-results

* The results page will display whatever the user entered as a search location on the previous page.
* Also the HTML page `title` on this and other pages is set to match the `h1` title.
* The breadcrumbs use the Nunjacks macro and link back to the A-Z page and the Find-a-Dentist search page.
* The Filter panel works (mostly), and uses a mixture of HTML copied from the real results page, and Nunjacks macros for `checkboxes`
* The number of filters applied is real.
* The selected filters are preserved when _Apply filter_ is clicked.
* The _Clear filter_ link doesn't work currently.
* The yellow `warning callout` uses the Nunjack macro, the _Your closest services ..._ is simply copied from the HTML.

The results (two of them) are copies of the HTML of real results.
* They are grouped by distance 'Within 0.5 miles'
* They contain all the hidden info about Ord-type, Org-id, etc.
* The second result includes a mockup of the new colourful tags, but doesn't use the full HTML of the Status Indicator partial.
* The _View dentist details_ link will work and lead to the live profiles pages.
* The _Plan your journey ..._ links partially work, in that they function but the origin is fixed and has nothing to do with the search location. But the results don't either.
* I have added an `if` around the first result (because it's _Not accepting new NHS patients_) that gives the impression that the filtering works.


## General notes
* The styling is off - I haven't included find-a-service specific JavaScript or CSS, although I think it's possible.
* There's no validation of the search term - NHS prototyping advises against including validation.
* Everything you see is fake - the search term *is not* converted into a real location.
* The results are hard-coded and don't related to the search term.
* There's no implementation of _Disambiguation_ in this prototype.
* The results page URL that find-a-dentist/results uses can't (I think) be replicated in the prototype.

It's not bad for a first attempt.