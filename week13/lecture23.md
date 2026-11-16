---
title: Validation, Uncertainty, and Small Multiples
layout: lecture
tags:
  - validation
  - uncertainty
  - small-multiples
  - accessibility
description: >-
  Validating viz, showing uncertainty, and small multiples.
date: 2026-11-16
---

## Validation

How do you know your visualization is actually useful? Is it more comprehensive, more revealing, more pleasant, or faster -- and more than _what_?

Why bother checking?

1.  The design space is huge
1.  Most designs are ineffective
1.  User-focused design is often an afterthought
1.  The "quality" of a visualization is subjective

notes:
"more than" what? Than just looking at numbers?  Than a previous visualization?  Than the state of the art?

Can you all think of a user experience that drives you nuts in your daily life? A pointless button in your email? A door that opens the wrong way? A noisy piece of machinery?

---

## Validation

What can a visualization designer get wrong?

- Misunderstand the needs of the domain expert or educator
- Interpret the data incorrectly
- Represent the data in a visually confusing way
- The software is too laggy or difficult to use in a practical setting

These four are the levels of Tamara Munzner's ["nested model"](https://doi.org/10.1109/TVCG.2009.111) (IEEE TVCG, 2009): domain, data abstraction, visual encoding, and algorithm. A mistake at an outer level breaks everything inside it.

notes:
Any other ideas?

The next three slides (methods of validation) are adapted from the same paper, which pairs each level with ways to check it.  Also in Munzner's book, Visualization Analysis & Design (2014), ch. 4.

---

## Methods of Validation

Before developing your visualization system:

1.  Observe and interview target users or audience members
1.  Justify interaction design plans against the academic literature and existing tools
1.  Do an analysis of the complexity of the system

---

## Methods of Validation

After developing your visualization prototype:

1.  Measure system performance
1.  Usability studies (formal and/or informal)
1.  Measure human time to complete a task, or number of user errors
1.  Do a field study - perhaps even collect user data with the system

notes:
You don't have to do all of these all the time, but depending on the project they might all be a good idea

Also, remember to respect user privacy when collecting user data. This is extremely sensitive.

---

## Methods of Validation

After publishing your visualization:

1.  Observe adoption rates
1.  Solicit anecdotal user feedback

notes:
This is especially valuable if you expect to have to make more than one visualization in your life. Building intuition for what works and what doesn't is a large part of the career success of a visualization designer.

In my lab (the Advanced Visualization Lab), we get this kind of feedback all the time, through lab demos and conference talks.

---

## Example Informal Validation: My Lab

<img src="images/inf_val.jpg" width="800"/>

In the Advanced Visualization Lab, we screen our films for audiences and ask what they learned -- not just what they liked.

notes: this is the kind of informal validation we do a lot of in the AVL.

we show the movie, then ask for feedback -- what worked and what didn't, but also what people actually learned from it.

---

## Validation in Final Project

Presentations on December 7 are your validation study.

- Each of you will be assigned **three other groups**, and you'll fill out a short feedback form during their talks.
- Every group gets **two minutes of Q&A**.

When you get your feedback, try to understand what is working for people and what is not. It will help hone your instincts.

---

## Validation Includes Everybody

When you ask "does this work?" -- work for _who_?

If you only ever test your viz by looking at it, you're only validating it for people who can see it the way you do.

Some quick checks you can do yourself, today:

- Can you get the main point with the color turned off? (Grayscale it!)
- Can you get to everything with just the keyboard? (Unplug your mouse.)
- What does a screen reader say about it? (VoiceOver: Cmd + F5 on a Mac. NVDA is free on Windows.)

We'll go _much_ deeper on accessibility on November 30. For now, keep it in the back of your head as we go.

---

## Final Project Check-in

- **We're forming groups today**, right after the break: 3-4 people, your choice.
- **Part Three is a Streamlit app, deployed on [Streamlit Community Cloud](https://streamlit.io/cloud).** See last week's slides and the `week12/streamlit/` examples.
- Presentations are on **December 7**, our last class: **8 minutes per group, plus 2 minutes of Q&A**.
- Your group **records its own talk**, and that recording is your video.
- Due dates for each part are on Canvas.

---

# Uncertainty

---

## Your Numbers Are Never Exact

Pretty much every number you plot has some uncertainty in it:

- It's a sample (a survey, a poll, a subset)
- It's a summary (a mean hides a whole distribution)
- It's a measurement (instruments have error)
- It's a prediction (weather, elections, models)

If you don't show it, people will assume your numbers are exact. And they'll read differences into noise.

Reading: FDV, [Visualizing uncertainty](https://clauswilke.com/dataviz/visualizing-uncertainty.html).

---

## "Error Bars" Can Mean Four Different Things

![](images/four_error_bars.png)

Same data, four different intervals. Two are about how sure we are of the _average_; two are about how spread out the _data_ is.

**Always say what your error bars are.** (Even researchers misread them: Cumming, Fidler & Vaux, ["Error bars in experimental biology"](https://doi.org/10.1083/jcb.200611141), _J. Cell Biology_, 2007.)

note:
also note the mean +/- sd one goes negative -- negative square feet!  that's a hint that mean/sd is the wrong summary for this data.

---

## Other Ways to Show Uncertainty

- **Show the distribution** -- box plots, violins, strips of points. Let people see the spread.
- **Gradients and bands** -- fade the interval out instead of a hard edge.
- **Hypothetical outcome plots** -- animate through plausible outcomes. People are better at "how often" than "what's a 95% interval." (Hullman, Resnick & Adar, ["Hypothetical Outcome Plots Outperform Error Bars and Violin Plots..."](https://doi.org/10.1371/journal.pone.0142444), _PLOS ONE_, 2015.)
- **Words** -- "between 12,000 and 15,000 square feet." Seriously! Especially for the public.

---

## Uncertainty and Accessibility

Here's something we found out building this week's notebook. With [maidr](https://py.maidr.ai/):

- A seaborn **point plot** with confidence intervals gets read as an _error bar_ chart. You can hear the interval for each item.
- A seaborn **bar plot** with confidence intervals gets read as... a bar chart. The error bars are just gone, and nothing tells you they're missing.

Tools quietly drop things. **Check.** And put the uncertainty in words, too.

---

# Small Multiples

---

## The Spaghetti Problem

![](images/spaghetti.png)

Six colors, lines crossing everywhere, and you're bouncing back and forth to the legend. (And six colors is already pushing it for color vision deficiencies.)

---

## Small Multiples

![](images/small_multiples.png)

One little chart per group, same scale, same position. Your eye compares _shapes_, no decoding required. (The name comes from Edward Tufte, _Envisioning Information_, 1990. See also FDV, [Multi-panel figures](https://clauswilke.com/dataviz/multi-panel-figures.html).)

```python
df["Decade"] = df["Year Constructed"] // 10 * 10   # not in the CSV!
by_decade = df.groupby(["Agency Name", "Decade"]).size().reset_index(name="Buildings")

alt.Chart(by_decade).mark_line().encode(x="Decade:O", y="Buildings:Q").properties(
    width=180, height=100
).facet(facet="Agency Name:N", columns=3)
```

(In the notebook, `df` is already cut down to the six agencies with the most buildings.)

---

## Shared or Independent Scales?

```python
.resolve_scale(y="independent")
```

- **Shared:** you can compare across panels. (Natural Resources built way more buildings than U of I.)
- **Independent:** you can see each panel's shape. But now comparing across panels is misleading!

Neither is wrong. Make the choice on purpose -- and say which one you made.

---

## Small Multiples and Accessibility

maidr can't read a faceted Altair chart at all -- it raises an error.

But the same small multiples built with matplotlib `subplots` get read as six separate line plots, which you can move between.

So, sometimes, the accessible choice is also a _library_ choice.

---

## On Your Own: Uncertainty and Small Multiples

Everything in this section is in `uncertainty_small_multiples.ipynb`, with the code -- go through it this week:

- bar chart of means, then means with confidence intervals
- four kinds of error bars, computed by hand
- box plots
- spaghetti to small multiples, shared and independent scales
- what survives in maidr, and what doesn't

Bonus lesson in there: putting several vega-lite `errorbar` charts on the same data into one `hconcat` currently computes the _wrong_ intervals, silently. Check your charts against numbers you computed yourself!

note:
not walking through this in class -- we need the time for groups and deploying.  the figures on the previous slides came from it.

---

## After the Break: Groups, Then Build

Right after the break, we form groups. Then every group starts from a Streamlit template, and leaves today with a deployed app.

While you're on break:

- Pull up your Part One dataset, and be ready to pitch it in one sentence
- Look around for people whose data (or questions) you like
- Make sure you have a GitHub account
