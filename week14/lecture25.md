---
title: Workflows and Reusability
layout: lecture
tags:
  - python
  - workflows
  - llms
description: >-
  This week we talked about making things reusable, and about what AI tools do to your charts.
date: 2026-11-30
---

# This Week: Putting it Together

This week we will focus on how to "put it all together" and turn your
visualization experiments into systems and workflows.

We will focus on Python for the time being.

Then: what AI tools do (and don't do) for your charts, with your own project as the test case.

---

# Reusability

Why would we want to "reuse"? Why is it worth our time and effort to make our
code and projects reusable?

- Prevent mistakes <!-- .element: class="fragment" -->
- Save time <!-- .element: class="fragment" -->
- Increase flexibility <!-- .element: class="fragment" -->
- Foster experimentation <!-- .element: class="fragment" -->

But I won't lie to you: this will take time, effort, and it's probably going to
be annoying. <!-- .element: class="fragment" -->

It's probably also worth it. <!-- .element: class="fragment" -->

---

# Reusability

There are two main approaches to constructing a reusable bit of code -- the
forward-thinking way, and the retrofitting way.

(Confession: I usually end up doing the second one, not the first.) <!-- .element: class="fragment" -->

---

## Reusability: Forward-thinking

[Think about what you're going to
do](https://illinois.pbslearningmedia.org/resource/1de0b56d-7049-4335-98e0-e8a4fd82b51e/pick-the-clothes-that-are-right-for-you-daniel-tigers-neighborhood/)
and how you might want to use your functions, and plan ahead.

- Put everything into functions! Even if you don't think you should! <!-- .element: class="fragment" -->
- Don't use globals, just use default arguments <!-- .element: class="fragment" -->
- Need to carry around some info? Maybe a "class" is a good idea! <!-- .element: class="fragment" -->
- Don't use the code from within the code. Write scripts to use the code. <!-- .element: class="fragment" -->

---

## Reusability: Retrofit

This one is the one I usually end up with. I don't figure out that I need to
do it until I'm waist-deep in copy/pasted code (usually in a notebook) and I
miss a parameter to change or something.

When you find yourself in this type of situation, here's what I recommend:

- Identify coarse pieces of code you use more than once <!-- .element: class="fragment" -->
- Pull anything that can be reused by varying parameters into functions <!-- .element: class="fragment" -->
- Put function definitions at the top of your file or notebook <!-- .element: class="fragment" -->
- Find places where you have data or "state" and jam them into dictionaries or dataclasses <!-- .element: class="fragment" -->
- Take all your functions and classes and put them in a different file <!-- .element: class="fragment" -->

---

## Reusability: Parameters

Compare these two pieces of code:

```python
plt.loglog(df['x'], df['y'], '-')
plt.xlabel("Stimulus Amount")
plt.ylabel("Response Function")
plt.savefig("resp.png")
```

and

```python
def make_plot(x, y, suffix = ""):
   plt.loglog(x, y, '-')
   plt.xlabel("Stimulus Amount")
   plt.ylabel("Response Function")
   plt.savefig(f"resp{suffix}.png")
make_plot(df['x'], df['y'])
```

What are some of the pros and cons of these approaches?

---

## Reusability: Interactivity

We have seen how to utilize interactivity with the `@ipywidgets.interact` decorator. For instance:

```python
@ipywidgets.interact(color = ["red", "green"])
def make_plot(color):
    plt.scatter(x, y, c = color)
```

We can also use `ipywidgets.interact` on functions that we have defined in
external files. For instance:

```python
from my_script import make_plot

ipywidgets.interact(color = ["red", "green"])(make_plot)
```

But, this can be clunky. You might prefer to write a wrapper function and use
the traditional `@ipywidgets.interact` method.

---

## Reusability: Interactivity

But can we expose interactivity from a function? You bet!

```
def make_interactive_plot(df):
    @ipywidgets.interact(...)
    def _make_plot(...):
        ...
    return _make_plot
```

Now, we can have some _external_ parameters to our function that are provided
to the internal parameters. For instance, we could use this to set filter
values via interactivity on a dataframe that is set through a function
argument.

---

## Reusability: Flexibility

The biggest reason you might want to focus on reusability is so that you can
repeatedly make changes to something without having a long process of
reinvention and reimplementation.

This can be useful both for the project you're working on _now_ as well as the
project you'll be working on _in the future_.

---

## Reusability: Your Streamlit App

Your Part 3 app probably has the same chart three times with different columns. Pull it out:

```python
# charts.py
import altair as alt

def ranked_bars(df, category, value, title):
    totals = df.groupby(category, as_index=False)[value].sum()
    return alt.Chart(totals, title=title).mark_bar().encode(
        x=alt.X(f"{value}:Q"),
        y=alt.Y(f"{category}:N", sort="-x", title=None),
    )
```

```python
# app.py
from charts import ranked_bars

st.altair_chart(ranked_bars(shown, "Agency Name", "Square Footage", title))
```

Fix the chart once, and it's fixed everywhere. (And totaling in pandas first means the browser gets a dozen rows, not thousands.)

---

# Functions and Classes

You can think about functions as blocks of code that aren't meant to retain
anything between calls, and classes as things that progressively build or
modify some collection of "state" or data.

In this class (haha) we have mostly eschewed using classes, because we have
been focused on single-purpose outputs. This is not the best long-term strategy!

When might we want one versus the other?

---

## Functions

Functions are the first tool in your toolbox when putting it all together.
Think of functions like [Mad Libs](https://en.wikipedia.org/wiki/Mad_Libs).

For instance:

<blockquote class="fragment" data-fragment-index=1>
<span class="fragment" data-fragment-index=2>It was a very </span>
<input type="text" value="[adjective]"/>
<span class="fragment" data-fragment-index=2>December morning in Matt's </span>
<input type="text" value="[adjective]"/>
<span class="fragment" data-fragment-index=2>data visualization class.  The students were all </span>
<input type="text" value="[adverb]">
<span class="fragment" data-fragment-index=2>checking their email while he </span>
<input type="text" value="[adverb]">
<span class="fragment" data-fragment-index=2>prattled on about something or another.</span>
</blockquote>

---

## Functions

You can define a function in python with `def`, as we have seen (implicitly)
before. This can receive both "positional" and "named" arguments. For
instance, in this function, there is one positional argument and there are two
named arguments:

```python
def my_function(filename, location = ".", write_header = False):
    ...
```

The `filename` argument is not optional, but both `location` and `write_header`
will use default values if not specified.

---

## Classes

We have mostly used classes in the context of traitlets, when we subclassed
`traitlets.HasTraits`. (In much of my work, I use traitlets in a similar way!)
Classes can have state, and can implement so-called "dunder" methods to provide
special behavior. The most important dunder method is `__init__`, which is
called when a class is created.

```python
class MyObject:
    def __init__(self, my_name):
        self.my_name = my_name

    def say_hello(self):
        print("Hello, this is %s" % (self.my_name))
```

Variables associated with the class will be stored and can be utilized within
an instance of an object. Note that they do not _have_ to be pre-declared.

---

## Classes: State and View

When dealing with classes, particularly for visualizations, it's important to
separate the "state" of the object from the "view" of that object. As an
example, we can imagine having an object that constructs a complex interactive
visualization that it implements in the special (single-under) method
`_ipython_display_`.

```python
class ...
    def _ipython_display_(self):
        range_slider = ipywidgets.IntRangeSlider(...)
        ...
        container = ipywidgets.HBox([ ... ])
        traitlets.link((self, 'range'), (range_slider, 'value'))
        display(container)
```

Here, we make no assumptions about how many other "views" onto the object
exist, and instead we focus on linking the current view to it using traitlets
linkages.

---

# Libraries

At some point you might think, alright, maybe it's time I put this all together
into something I can use lots of times, and maybe somebody else will want to as well.

(That second part is optional, of course.)

How do we make that transition?

---

## Libraries: Layout

The first iteration of your "library" should just be a single `.py` file, next
to your application code. So for instance, if you find yourself using the same
function over and over, toss it into its own file, import that file, and use
it. That's it!

(When doing this in a Jupyter notebook, it's often best to either use the
deep-reloading capabilities of IPython or to restart your kernel when you edit
the file.)

But what if you want to use it in multiple projects? That's where things get a bit trickier.

---

## Libraries: Layout

A basic Python package looks something like this:

```
my_package/pyproject.toml
my_package/README.md
my_package/src/my_package/__init__.py
my_package/src/my_package/charts.py
my_package/tests/test_charts.py
```

The important parts here are `pyproject.toml` (the name, version and dependencies) and the `src/my_package` directory (your code). Tests, docs and examples are next, once it's worth it.

---

## Libraries: Make this easy

This sure seems like a lot to keep straight, right?

Fortunately, the same tool we've been using all semester does it for you. [`uv`](https://docs.astral.sh/uv/concepts/projects/init/) can create the whole layout:

```bash
$ uv init --package my_package
$ cd my_package
$ uv add pandas altair
```

Then, from any other project: `uv add ../my_package` (or a GitHub URL).

Want more structure -- docs, tests, CI? [Cookiecutter](https://cookiecutter.readthedocs.io/en/latest/) templates can generate all of that.

---

# AI Tools and Your Charts

---

## You're Using Them

Now that you've got a deployed app and real data, let's look hard at one of the tools you're probably using to build it.

Many of you are probably using ChatGPT, Claude, Copilot and friends to write plotting code. That's allowed in this class, within limits -- see [the policy in the syllabus](../syllabus.html). So let's talk about using them _well_.

These tools are very good at producing a chart that _runs_. They are much less good at producing a chart that's _right_.

---

## Try It (10 minutes)

With your group:

1. Give an LLM the column names of your dataset and ask it for a Streamlit chart that answers a question you care about.
2. Run what it gives you.
3. Now critique it, using what we've learned this semester:

- Does it actually answer the question?
- **Are the numbers right?** Check one or two against pandas yourself.
- Did it invent a column, or a unit, or a fact?
- Is the title a sentence that says something? Are the axes labeled, with units?
- If it's a map: is it a rate, or a population map?
- Do the colors pass 3:1 ([WCAG non-text contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html))? Is color the only encoding?
- What does it sound like in maidr?

---

## What We Usually Find

Some of the most common problems:

- Default colors and default titles ("Square Footage by Agency Name")
- Axes that start somewhere misleading, or a log scale nobody asked for
- A plausible-looking aggregation that's subtly wrong (a mean of means, a sum that should be a count)
- Confident text about the data that the data doesn't support
- Nothing at all for accessibility

None of these throw an error. You have to _look_.

---

## Our Policy, in Practice

From [the syllabus](../syllabus.html): LLMs are for brainstorming, getting started, and improving your writing -- not the main source of your work. If you use one, you need to include:

- **Which LLM, and when** you used it
- **The prompt** you gave it
- **Your validation plan** -- for code, your own tests showing it does what you think, and a few sentences on how those tests relate to the prompt
- **Which parts** are AI-generated, clearly marked

For your final project, put this in your **About** tab, or in a `LLM_USAGE.md` in your repo.

Honestly? Writing the validation plan is how you'll catch the mistakes in the last slide.

---

## Next Up

After the break: making all of this _accessible_. Then: what's happening on December 7.
