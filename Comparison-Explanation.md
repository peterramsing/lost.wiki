## Responsive
Does the grid work on a variety of devices out of the box? Are widths and gutters sized in percentages?

## Small learning curve
How many hours does it take to become intimately familiar with all the features of the grid? Can you begin working with it and understand what's going on behind the scenes quickly?

## Easy-to-implement
How modular is the package? Do you have to install a bunch of pieces for it to work? How long does it typically take to setup a project with the grid system?

I suppose this is in the eye of the beholder. Someone who is a master of Susy could implement it into their workflow very quickly. But the test is designed for people just starting off with the framework, and how quickly the library could be converted to work with *any* workflow.

## Works with Masonry
Does the grid work with plugins like [jQuery Masonry](http://masonry.desandro.com/) and [Isotope](http://isotope.metafizzy.co/)?

## Terse markup
Can you create columns with just one wrapping element?

## On-the-fly grids
Are you stuck with a set number of columns? Even if you can modify the base number of columns you have, are you stuck using that many columns (e.g. 16 or 24)? Can you make a grid for one section of your site, and immediately below that create another grid?

## Clean markup
Do you have to add several classes to elements in your markup for the grid to function?

## Real gutters
http://imgur.com/a/OWyOQ provides a good explanation of what real gutters are, but in short, are the gutters between columns created by padding or an actual space between them (typically margin)?

## Sass support
Does the grid support Sass/SCSS?

## Stylus support
Does the grid support Stylus?

## LESS support
Does the grid support LESS?

## CSS support
Does the grid support vanilla CSS?

## No Additional Ratio Context
In some form or fashion almost every ratio grid system requires you to tell it what a column's container's size is. This is how it's able to calculate a nested column's size.

Imagine a 1000px wide container with 2 divs in it. Each div is 49% wide with a 2% margin between them. You will end up with  490px wide divs with a 20px gutter between them. Now imagine you have to nest 2 divs within one of those 490px wide divs. The 2% gutter between the nested elements won't be 20px anymore since you're asking for 2% of 490px.

In order for ratio grid systems to calculate the difference, you need to tell it "This is 2% of something that's 49% wide."

Lost doesn't need to this if you're leveraging the default `calc()` syntax. It's the only grid system that can do this.

## Consistent Gutters on All Sides
Does the grid have horizontal gutters that are the exact same size as the vertical gutters?

Non-`calc()` grid systems cannot do this no matter what.

## Lightweight
What does the library look like? Can I read through it's source code quickly?

What does the output code look like? Does it apply a dozen CSS rules? Is it overriding dozens of CSS rules? How bloated is the CSS it generates?

How many stylesheets do I have to dig through to see the source code? How bloated is the CSS file that I have to import?

## Vertical Grids
Can you make vertical grids with it?

## Waffle Grids
Can you make a grid that spaces out blocks both horizontally as well as vertically?

## Fixed Gutters
Are gutters a very specific width? For instance, `30px` **exactly**, not `29.5633px`, but `30px` on the dot. Can you pass other values to these gutters? For instance, `2rem`?

## Flexbox Grids
Can you create Flexbox friendly grids? Are elements within your grid Flexbox elements?