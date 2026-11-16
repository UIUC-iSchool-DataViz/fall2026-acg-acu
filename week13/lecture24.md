---
title: Build Your Viz for the Public
layout: lecture
tags:
  - streamlit
  - final-project
  - deployment
  - presentations
description: >-
  A workshop: forming final project groups, turning your project into a Streamlit app for the public,
  deploying it before you leave today, and planning your presentation and video.
date: 2026-11-16
---

# Build Your Viz for the Public

For the rest of today, we're going to build.

1. **Form your groups** -- and pick your data
2. **From notebook to app** -- a template you can steal
3. **Deploy it today** -- every group leaves with a URL
4. **Presenting your work** -- ten minutes, a video, and feedback
5. **Group time**

---

# Form Your Groups

---

## Groups: 3-4 People, Your Choice

1. **Pitch** (one sentence each): your Part One dataset, and the question you found most interesting in it.
2. **Find your people.** Groups of 3 or 4. Shared interest in a dataset or a question is a great reason to team up.
3. **Pick one dataset** for Parts Two and Three. (Combining datasets is fine, if you can say why.)
4. **Sign up as a group on Canvas** before you leave.
5. **Clear your dataset with me or Yilin.**

Not finding a group? Come find us. Nobody gets left out.

note:
balance stragglers at the end.  a group of 2 is better than a group of 5.

---

# From Notebook to App

---

## The Template

`week13/streamlit/part3_template.py` is a skeleton for Part 3. It runs as-is, with the Illinois building inventory, but it's meant to be gutted and filled with _your_ data.

```bash
uv run streamlit run week13/streamlit/part3_template.py
```

Look for the `CHANGE THIS` comments. Those are the parts that are yours.

---

## The Structure: A Martini Glass

Remember from week 12? You lead, and then you let go.

| Tab | What goes in it |
| --- | --- |
| **The Story** | The main point in words, computed from the data, plus one or two annotated charts |
| **Explore** | Controls and charts to poke at |
| **Data** | The table, and a download button |
| **About** | Where the data comes from, what you did to it, who made it |

```python
story, explore, data, about = st.tabs(["The Story", "Explore", "Data", "About"])

with story:
    st.markdown(summary)
    render_maidr(story_chart)
```

---

## Loading Your Data

Put your data file in your repo, next to your script.

```python
DATA_FILE = pathlib.Path(__file__).parent / "my_data.csv"

@st.cache_data
def load_data():
    raw = pd.read_csv(DATA_FILE)
    df = raw[raw["Year Constructed"] > 0]   # your cleaning goes here
    return df, len(raw) - len(df)
```

- Paths relative to `__file__` work the same on your laptop and in the cloud
- Do your cleaning _once_, here -- and keep track of what you threw away, so you can say so in the About tab
- Too big for GitHub? Aggregate it first, and commit the smaller file

---

## If Your Data Comes from an API

Your repo is public. If you commit an API key, assume somebody has it.

**Locally**, in `.streamlit/secrets.toml` (which is in our `.gitignore`):

```toml
MY_API_KEY = "abc123"
```

**On Streamlit Community Cloud**, paste the same thing into your app's _Settings → Secrets_.

**In your code:** `st.secrets["MY_API_KEY"]`

note:
if somebody does commit a key: revoke it and make a new one.  deleting the commit doesn't help, it's already out there.

---

## The Story Is Computed (From the Data)

```python
first = by_agency.iloc[0]
st.markdown(
    f"The **{first['Agency Name']}** alone has "
    f"**{first['Square Footage'] / total:.0%}** of it."
)
```

The same goes for the chart title: `f"The {first['Agency Name']} has more building space than any other agency"`.

If you typed the numbers in by hand, they'd go stale the moment you changed your cleaning. Computed, they can't.

---

## Things We Found Building These Examples

Every one of these silently made a chart worse, with no error message:

- **Bars in alphabetical order.** `sort="-x"` gets ignored once you layer a text label on top of a bar chart. Pass the order explicitly.
- **`width="container"` comes out zero pixels wide** inside `render_maidr`. Use a number.
- **Time axes read aloud as milliseconds.** maidr announced "time is 1,793,952,000,000." A text label like "1960s" or "Tue 3 PM" fixes it.
- **Maps read aloud as ID numbers.** "id is 2" is Alaska. Pair a map with a sorted bar chart.

The lesson: **look at it, and listen to it.** Every time.

---

# Deploy It Today

---

## Why Today?

Because the first time you deploy should not be the night before presentations.

Things that go wrong on deploy, that never go wrong on your laptop:

- A package missing from `requirements.txt`
- A data file at a path that only exists on your machine
- A data file too big for GitHub
- An API key that's in your `secrets.toml` but not in the cloud's Secrets

We want to find all of these _while Yilin and I are in the room_.

---

## Deploying, Step by Step

1. Make a **public** GitHub repo for your group.
2. Copy in `part3_template.py` and `requirements.txt` from `week13/streamlit/`, and your data file.
3. Commit and push.
4. Go to [share.streamlit.io](https://share.streamlit.io), sign in with GitHub, and **Create app**.
5. Pick your repo, branch, and `part3_template.py`.
6. Wait a couple of minutes, and you've got a `something.streamlit.app` URL.

**Before you leave:** send your app's URL to me and Yilin.

It doesn't have to be finished. It just has to be _deployed_. Then every push after this is just an update.

---

## If It Breaks

Click **Manage app** in the bottom right of your deployed app to see the logs.

- `ModuleNotFoundError` → add it to `requirements.txt`
- `FileNotFoundError` → is the file committed? Is the path relative to your script?
- `StreamlitSecretNotFoundError` or `KeyError` → add the key under Settings → Secrets
- Works locally, but the cloud is out of memory → load less data, or aggregate it first

Still stuck? Grab one of us.

---

# Presenting Your Work

---

## Eight Minutes Is Not Very Long

On December 7, each group gets **8 minutes to present, plus 2 minutes of Q&A**. Here's a shape that works:

1. **The point** (1 minute) -- your one sentence. Say it first!
2. **The data** (1 minute) -- what it is, where it came from, who it's for
3. **The story** (3 minutes) -- walk through your Story tab, then show one or two things in Explore
4. **One decision** (2 minutes) -- something from your Part 1 notebook that you changed for the public, and why. Stumbling blocks count!
5. **What's next** (1 minute) -- what you'd do with more time

Then **2 minutes of questions**. We'll keep time, and we'll cut you off at 8!

Don't show code. Don't read the screen to us.

note:
the "one decision" part is my favorite part of these -- seeing the viz-for-self version next to the public version.

---

## Live Demos Go Wrong

- **Wake your app up first.** Apps on Community Cloud go to sleep when nobody visits, and take a minute to wake up. Open it before class.
- **Have screenshots** in case the Wi-Fi or the app doesn't cooperate.
- **Zoom in** in your browser. What's readable on your laptop is not readable from the back of the room.
- **One person drives**, so nobody is saying "no, click the other one."
- **Practice with a timer.** Everybody runs long the first time.

---

## The Video

Your video is **a recording of your talk**, and your group records it yourselves. Due date is on Canvas.

- Do a full run-through and record it: Zoom, or any screen recorder, with your voices over the app
- That's also your practice run -- and your backup, if the live demo goes wrong on the 7th
- Show the **app**, not slides about the app
- **Turn on captions**, and fix the automatic ones. They will get your dataset's jargon wrong!
- Watch it once all the way through before you submit it

Remember: we're about to spend a whole class on accessibility. Your video is part of your project, too.

---

## Giving Feedback on December 7

Each of you will be assigned **three other groups**. During their talks, you'll fill out a short feedback form (link on Canvas, once groups are set).

Good feedback is specific:

- What did you think their one sentence was? Did it match theirs?
- Was there a moment you got lost?
- One thing that worked, and one thing you'd change
- Did anything depend on color alone, or on seeing the screen?

Ask questions in Q&A, too -- it's the best validation they'll get.

---

## Try It (5 minutes)

With your group:

1. Write down your **one sentence**. Not a topic ("building ownership"), a claim ("the University of Illinois owns a quarter of the state's building space").
2. Say it out loud to the group next to you.
3. They tell you what they think your project is about. Does it match?

---

# Group Time

---

## Before You Leave

- [ ] You're in a group, and signed up on Canvas
- [ ] Your dataset is cleared with me or Yilin
- [ ] Your group's app is deployed, and you've sent us the URL
- [ ] You've started swapping in your own data
- [ ] Your one sentence is written down
- [ ] You've roughed out who presents which part
- [ ] If you used an LLM today, you wrote down the prompt ([syllabus policy](../syllabus.html))

**Next time (November 30):** what AI tools do to your charts, and then we go deep on accessibility and you'll audit your app. Presentations are **December 7**!
