# Eesha's blog — setup guide

Your blog is made of these files:

```
index.html                              the website (design, layout and code)
posts.json                              the list of your posts
posts/from-trading-to-data-science.md   your first article
README.md                               this guide
```

Do the steps in order. Steps 2 to 4 are optional: the blog works without them, and each one switches on one feature.

---

## 1. Put the blog online (GitHub Pages)

1. Sign in at github.com and create a **new repository**.
   - Name it exactly `YOUR-USERNAME.github.io` (for example `eeshainamdar.github.io`).
   - Make it **Public**.
2. Click **Add file → Upload files** and drag in everything from this folder, **including the `posts` folder**. Click **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two, your blog is live at `https://YOUR-USERNAME.github.io`.

> The blog won't load posts if you double-click `index.html` on your computer. That's normal, because browsers block it. It works once it's online.

---

## 2. Turn on likes and comments (giscus)

Readers need a free GitHub account to like or comment. Comments are saved in your repository's **Discussions** tab, so you can moderate them there.

1. In your repository, go to **Settings → General → Features** and tick **Discussions**.
2. Install the giscus app: go to https://github.com/apps/giscus, click **Install**, and choose **Only select repositories** → your blog repository.
3. Go to https://giscus.app and scroll to **Configuration**:
   - Repository: type `YOUR-USERNAME/YOUR-USERNAME.github.io`. You should see a green "Success!" message.
   - Discussion Category: choose **Announcements** (so only you can start threads, and readers comment inside them).
4. Scroll to **Enable giscus**. In the code shown there, copy the values of `data-repo`, `data-repo-id`, `data-category` and `data-category-id`.
5. Open `index.html` on GitHub (click it, then the ✏️ pencil icon). Near the top, find the **SETTINGS** block and paste them in:

```js
giscusRepo: "eeshainamdar/eeshainamdar.github.io",
giscusRepoId: "R_kgDO...",
giscusCategory: "Announcements",
giscusCategoryId: "DIC_kwDO...",
```

6. Click **Commit changes**. The heart, thumbs-up and comment box now show at the end of every post.

---

## 3. Turn on the contact form (Formspree)

Messages arrive in your email inbox. The free plan allows 50 messages a month.

1. Sign up at https://formspree.io with the email address where you want to receive messages.
2. Click **+ New form**, name it "Blog contact", and create it.
3. You'll see an endpoint like `https://formspree.io/f/xyzabcde`. Copy the last part (`xyzabcde`).
4. In `index.html`, in the SETTINGS block, set:

```js
formspreeId: "xyzabcde",
```

5. Commit, then send yourself a test message from the blog. Formspree may ask you to confirm the first one.

---

## 4. Add your LinkedIn

In the SETTINGS block, set:

```js
linkedin: "https://www.linkedin.com/in/your-profile/",
```

A LinkedIn link then appears in the About section and the footer.

---

## Adding a new post

You never need to touch `index.html` to add a post.

1. In the `posts` folder, click **Add file → Create new file**. Name it something short with hyphens, for example `posts/my-first-hackathon.md`. That name (without `.md`) is the post's **slug**.
2. Write the post in Markdown:

```md
## 🚀 A heading

A normal paragraph.

**Bold text**, a [link](https://example.com), and a list:

1. First point
2. Second point

> 💡 A highlighted pink box (start the line with >)
```

3. Open `posts.json` and add your post at the top of the list. Mind the commas between posts:

```json
[
  {
    "slug": "my-first-hackathon",
    "title": "What my first hackathon taught me",
    "date": "2027-01-20",
    "summary": "One or two sentences that appear on the home page and under the title."
  },
  {
    "slug": "from-trading-to-data-science",
    ...
  }
]
```

4. Commit. Within a minute the post appears on the home page, newest first, with its own likes and comments.

**Tip:** if the home page shows "Posts could not be loaded", there's usually a missing comma or quote in `posts.json`. Paste it into https://jsonlint.com to find the mistake.

---

## Editing the article

Open `posts/from-trading-to-data-science.md` on GitHub, click the ✏️ pencil, edit, and commit.
