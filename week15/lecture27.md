---
title: Final Presentations
layout: lecture
tags:
  - presentations
  - d3
description: >-
  Final project presentations, peer feedback, and one last treat: a quick
  introduction to D3.
date: 2026-12-07
---

# Final Presentations

Today is your day.

---

## How Today Works

- **8 minutes per group, plus 2 minutes of Q&A.** We'll keep time, and we'll cut you off at 8!
- **Be ready to go when the group before you starts their Q&A.**
- We'll take a break about halfway through.
- At the end: one last treat.

note:
call out the order and the break time out loud.  check that everybody's app is awake.

---

## Before You Present

- **Wake your app up.** Right now, if you haven't already. Community Cloud apps go to sleep, and they take a minute to come back.
- **Zoom in** in your browser. The back row will thank you.
- **One person drives.**
- **Have your backup ready**: your recording or your screenshots.

If the live demo goes sideways, switch to the backup and keep going. Nobody minds. Really.

---

## The Shape of a Talk

1. **The point** (1 minute) -- your one sentence. Say it first!
2. **The data** (1 minute) -- what it is, where it came from, who it's for
3. **The story** (3 minutes) -- walk through your Story tab, then one or two things in Explore
4. **One decision** (2 minutes) -- something you changed for the public, and why
5. **What's next** (1 minute) -- what you'd do with more time

And tell us **one accessibility thing you found and fixed**.

Don't show code. Don't read the screen to us.

---

## While Others Present

You're assigned **three other groups**. During their talks, fill out the feedback form on Canvas.

Good feedback is specific:

- What did you think their one sentence was? Did it match theirs?
- Was there a moment you got lost?
- One thing that worked, and one thing you'd change
- Did anything depend on color alone, or on seeing the screen?

And **ask questions** in Q&A. It's the best validation they'll get.

---

## Still To Do

- **Your video**: a recording of your talk, with captions on and fixed. Due date is on Canvas.
- **Feedback forms** for your three assigned groups.
- Check Canvas for everything else that's due.

---

# Presentations

<!-- .slide: data-background-color="#13294b" -->

<span style="color: white">Let's go!</span>

---

# That's the Semester

Thank you, all of you.

The tools will change. The questions won't:

- Who is this for?
- What do I want them to see?
- Is it honest?
- Can everybody use it?

---

# One Last Treat: D3

---

## You've Been Looking at D3 All Semester

Remember this, from week 2?

<div class="fig-container" data-style="height: 560px;" data-file="../week02/figures/drawline.html" data-markdown=true>
</div>

That's [D3](https://d3js.org/). So were the transformation and colormap demos in week 3, and the scientific visualization figures in week 12.

note:
drag the endpoints around.  vega -- the thing under altair -- grew out of the same research world as d3.

---

## What Is D3?

[D3.js](https://d3js.org/) -- "Data-Driven Documents" -- is a JavaScript library for binding data to elements on a web page, and then changing those elements based on the data.

It is _not_ a charting library. There's no `bar_chart()` function.

Instead, it's a set of building blocks: selections, scales, axes, shapes, transitions. You put them together yourself.

That's more work. It's also why so many of the most memorable visualizations on the web are built with it.

---

## Getting D3

The easiest way to try D3 is in [Starboard](https://starboard.gg), like we used in week 11, or in an [Observable](https://observablehq.com/) notebook.

Or, in any HTML page:

<pre><code class="html">&lt;script src="https://cdn.jsdelivr.net/npm/d3@7"&gt;&lt;/script&gt;</code></pre>

(D3 version 7 is current. If you find an example online that uses `d3.event`, it's from version 5 or earlier, and it won't work as-is!)

---

## The Big Idea: Data and Elements

In D3, we connect a **data item** to an **element** in the document.

Usually, that's an element in an SVG -- a `line`, `circle`, `rect` or `text`.

The workflow:

1. **Select** all the elements of some kind
2. **Bind** them to an array of data
3. **Set** their attributes based on their data

The core pieces:

- `.select()` and `.selectAll()`
- `.data()` and `.join()`
- `.attr()` and `.style()`
- `d3.scaleLinear()`

---

## SVG Building Blocks

We'll mostly use:

- [`rect`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/rect) -- `x`, `y`, `width` and `height`
- [`circle`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/circle) -- `cx`, `cy`, and `r`
- [`line`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/line) -- `x1`, `x2`, `y1` and `y2`
- [`text`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text) -- `x`, `y`, and its contents

Each one can be styled with standard SVG and CSS.

We need somewhere to put them -- an SVG "canvas":

```javascript
const svg = d3.create("svg")
  .attr("width", 300)
  .attr("height", 300);
```

or, in plain HTML: `<svg id="my_svg"></svg>`, then `d3.select("#my_svg")`.

---

## Values or Functions

We'll often pass a _function_ instead of a value. Both of these are fine:

```javascript
.attr("cx", 1.0)          // every element gets 1.0

.attr("cx", d => d.x)     // each element gets its own data's x
```

The function gets called once per element, with that element's data as `d`.

This is the whole trick. Everything else builds on it.

---

## Let's Make Circles

```javascript
const dataset = [
  { x: 100, y: 200, radius: 15 },
  { x: 150, y: 300, radius: 30 },
];

svg.selectAll("circle")
  .data(dataset)
  .join("circle")
  .attr("cx", d => d.x)
  .attr("cy", d => d.y)
  .attr("r", d => d.radius)
  .style("fill", "black");
```

What does this do?

note:
selectAll finds zero circles.  data says "there should be two."  join makes the missing ones.  older examples write .enter().append("circle") -- same idea, more typing.

---

## Scales

Our data is rarely in pixels. A **scale** maps from data space (the _domain_) to screen space (the _range_):

```javascript
const xScale = d3.scaleLinear()
  .domain([0.0, 1.0])
  .range([0, 300]);

xScale(0.5)  // 150
```

Then use it when setting attributes:

```javascript
.attr("cx", d => xScale(d.x))
```

Remember: in SVG, y goes _down_. So for y, flip the range: `.range([300, 0])`.

---

## Handing Off a Selection: `.call()`

Sometimes we want to do a _bunch_ of things to a selection, and keep that code in one place. So we write a function that takes a selection:

```javascript
function highlight(selection) {
  selection
    .style("fill", "orange")
    .attr("stroke", "black");
}
```

We could write `highlight(svg.selectAll("circle"))`. But D3 gives us a way to do it in the middle of a chain:

```javascript
svg.selectAll("circle")
  .call(highlight)        // same as highlight(the selection)
  .attr("r", 20);         // ...and we keep going
```

`.call(f)` runs `f` on the selection, then hands back **the same selection**, so the chain continues.

note:
this is the one that trips everybody up.  it is not "call this function on each element" -- it's called once, with the whole selection.  that's what attr(fn) is for.

---

## Axes Are Functions

`d3.axisBottom(xScale)` doesn't draw anything. It gives you back an **axis function**: hand it a group (`<g>`), and it fills that group with the tick lines and labels.

So we make a group, move it into place, and `.call()` the axis on it:

```javascript
const xAxis = d3.axisBottom(xScale)
  .ticks(5)
  .tickFormat(d3.format(".1f"));

svg.append("g")
  .attr("transform", `translate(0, ${height - margin})`)
  .call(xAxis);
```

`axisBottom` vs. `axisLeft` just says which side the labels go on. Where the axis _goes_ is up to us, with `transform`.

---

## Making Room: Margins

If the scale's range is the whole SVG, the axis labels fall off the edge. So we leave a margin, and shrink the range:

```javascript
const width = 500, height = 500, margin = 40;

const xScale = d3.scaleLinear()
  .domain([0, 4.5])
  .range([margin, width - margin]);

const yScale = d3.scaleLinear()
  .domain([0, 4])
  .range([height - margin, margin]);   // flipped!
```

Layout is _our_ job in D3. This is where you start to appreciate everything Altair was doing for you.

note:
d3_circles.html does exactly this -- show the source.

---

## Lots of Scales

D3 has [many kinds of scales](https://d3js.org/d3-scale). Two more useful ones:

**Band scales** for categories (think: bar charts):

```javascript
const band = d3.scaleBand(["low", "medium", "high"], [0, 300]).padding(0.1);
band("medium")   // where the "medium" bar starts
band.bandwidth() // how wide each bar is
```

**Color scales**, with built-in colormaps:

```javascript
const color = d3.scaleSequential(d3.interpolateViridis).domain([1, 100]);
```

(Viridis! From week 3!)

---

## Helpers for Arrays

[d3-array](https://d3js.org/d3-array) has handy functions for setting up scales:

- `d3.min`, `d3.max`, `d3.minIndex`, `d3.maxIndex`
- `d3.extent` -- gives `[min, max]`, exactly what `.domain()` wants
- `d3.sum`, `d3.mean`, `d3.median`, `d3.quantile`, `d3.variance`

All of them take an "accessor" function too:

```javascript
xScale.domain(d3.extent(dataset, d => d.x));
```

---

## Events

We can listen for events -- like `click` -- and respond. The handler gets the event, and the element's data:

```javascript
svg.selectAll("circle").on("click", (event, d) => {
  d3.select(event.currentTarget).attr("r", d.radius * 2);
});
```

---

## Transitions

Change attributes _smoothly_ with a transition. `duration` and `delay` are in milliseconds:

```javascript
svg.selectAll("circle")
  .transition()
  .duration(2000)
  .attr("cx", d => xScale(d.x2))
  .attr("cy", d => yScale(d.y2));
```

D3 interpolates ("tweens") between the old and new values. Numbers, colors, even transforms.

(Remember week 14: keep motion short, and respect "reduce motion.")

---

## Putting It Together

<div class="fig-container" data-style="height: 600px;" data-file="figures/d3_circles.html" data-markdown=true>
</div>

note:
click a circle, then press move.  the code is in week15/figures/d3_circles.html -- about 60 lines.

---

## Not Just SVG

D3 can select and change _anything_ on the page, not just SVG:

```html
<p id="my_hi">hi there</p>
```

```javascript
d3.select("#my_hi")
  .style("color", "orange")
  .text("hello from d3");
```

---

## Transformations

SVG has [transforms](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform): translate, rotate, scale, skew. We set them with `.attr`, as a string:

```javascript
svg.selectAll("circle")
  .attr("transform", (d, i) => `skewY(${i * 5})`);
```

Using the index `i` of each data point, every element gets a different transform.

---

## Paths

For lines and curves, D3 has shape generators that build an SVG `path`:

```javascript
const line = d3.line()
  .x(d => xScale(d.x))
  .y(d => yScale(d.y))
  .curve(d3.curveCatmullRom.alpha(0.5));

svg.append("path")
  .attr("d", line(myPoints))
  .attr("fill", "none")
  .attr("stroke", "black");
```

---

## Brushing

Remember brushing in Altair? In D3 you build it yourself -- but the brush itself is provided. And like an axis, a brush is a function you `.call()` on a group:

```javascript
const brush = d3.brush()
  .extent([[0, 0], [300, 300]])
  .on("brush", ({ selection }) => {
    console.log(selection);  // [[x0, y0], [x1, y1]], in pixels
  });

svg.append("g").call(brush);
```

What would you do with `selection`? (Hint: `xScale.invert`.)

And remember: a brush needs a keyboard alternative!

---

## Loading Data

`d3.json` and `d3.csv` load data from a URL. They're _asynchronous_, so we `await` them:

```javascript
const neos = await d3.json(
  "https://uiuc-ischool-dataviz.github.io/fall2026-acg-acu/data/near_earth_objects_2026.json"
);
```

That's all 2,640 near-earth asteroids and comets first observed in 2026 -- right up to yesterday -- from JPL's [Small-Body Database](https://ssd-api.jpl.nasa.gov/doc/sbdb_query.html).

(We used to use a file from NASA's open data portal, with objects found from 2010 to 2015. That link is gone now. Data disappears! Keep a copy: `near_earth_objects.json` is still in the course repo.)

Every value comes in as a **string**. Convert before you scale:

```javascript
.attr("cx", d => xScale(+d.moid_au))
```

---

## Experiment Time: A Near-Earth Object Explorer

Each object has:

- `designation`, `discovery_date` (first observed), `orbit_class` (Apollo, Amor, Aten, Atira, comets)
- `moid_au` -- how close its orbit gets to Earth's, in AU
- `q_au_1`, `q_au_2` -- closest and farthest distance from the Sun, in AU
- `period_yr`, `i_deg` (inclination), `h_mag` (brightness; smaller is bigger)
- `pha` -- is it a "potentially hazardous asteroid"? (`Y`, `N`, or `n/a` for comets)

Some values are missing. (Of course they are.)

1. Sketch a design in your group. What's the point?
2. Compare designs as a class.
3. Build one together.

note:
only 26 of the 2,640 are PHAs.  the one comet has no h_mag -- filter with d => d.h_mag !== undefined.  good first charts: moid vs. h_mag colored by pha, or discoveries per week with d3.timeWeek and d3.rollup.  the 2018 file (202 objects, 2010-2015) uses the same fields if the network is slow.

---

## Where to Go From Here

- [d3js.org](https://d3js.org/) -- the docs, with lots of examples
- [Observable's D3 gallery](https://observablehq.com/@d3/gallery) -- hundreds of examples to take apart
- [Observable Plot](https://observablehq.com/plot/) -- a higher-level library, from the D3 folks. Closer to Altair!
- [Svelte](https://svelte.dev/) + D3 -- a popular way to build interactive web graphics today

You know how to think about data, marks, channels, scales and interaction now. That all carries over.

---

# Thank You!

Go make something great.
