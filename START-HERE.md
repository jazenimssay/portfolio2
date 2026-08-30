# Getting your portfolio online

Follow this in order. Nothing here needs coding, and everything used is free.

Roughly 20 minutes. Take a break between Part 2 and Part 3 if you like — the
site is already live by then.

You will need:
- The unzipped project folder
- An email address
- A browser

---

# PART 1 — Put the files on GitHub

GitHub is where your website's files live. Think of it as a folder in the cloud.

### 1.1 Make an account
Go to **github.com** and click **Sign up**. Verify your email when asked.

### 1.2 Create a place for the site
1. Once logged in, click the **+** in the top-right corner
2. Choose **New repository**
3. **Repository name:** `portfolio`
4. Leave it set to **Public**
5. Do NOT tick "Add a README file"
6. Click **Create repository**

### 1.3 Upload the files
You'll land on a page with setup instructions. Ignore all of it except one link.

1. Find the line that says *"uploading an existing file"* and click it
2. On your computer, unzip the project and **open the folder**
3. Select everything INSIDE it — on Windows `Ctrl+A`, on Mac `Cmd+A`
4. Drag it all into the browser window

**Important:** drag the *contents*, not the folder itself. You should be
dragging `index.html`, `admin`, `assets`, and the rest all together.

5. Scroll down and click **Commit changes**

**Check it worked:** you should now see a file list including `index.html`,
`admin`, `assets`, `netlify.toml`, `robots.txt`. If you only see one folder,
you dragged the folder instead of its contents — delete it and try again.

---

# PART 2 — Put the site on the internet

Netlify takes the files from GitHub and serves them as a real website.

### 2.1 Make an account
1. Go to **netlify.com** and click **Sign up**
2. Choose **Sign up with GitHub** — this matters, it connects the two
3. Click **Authorize** when GitHub asks

### 2.2 Connect your files
1. Click **Add new site** → **Import an existing project**
2. Choose **Deploy with GitHub**
3. Click **Authorize** / **Configure** if asked, and allow access to your
   repositories
4. Pick your `portfolio` repository from the list
5. On the settings screen, **change nothing**. Build command and publish
   directory are already handled.
6. Click **Deploy**

Wait about a minute. When it says **Published**, your site is live.

### 2.3 See it
Near the top you'll see a web address like `random-name-123.netlify.app`.
Click it. That's your site, online.

**Want a nicer address?** Site configuration → Domain management →
Options → Edit site name. Change it to something like `yassmine-ouaras`.

---

# PART 3 — Turn on your editor

This is what lets you add and edit projects without touching code.

### 3.1 Switch on accounts
1. In your Netlify site, click **Site configuration** in the left menu
2. Click **Identity** in that menu
3. Click **Enable Identity**

### 3.2 Lock it to just you
Still on the Identity page:

1. Find **Registration preferences**
2. Click **Edit settings**
3. Change it to **Invite only**
4. Click **Save**

**Don't skip this.** Without it, anyone could sign up and edit your site.

### 3.3 Allow the editor to save changes
Still on the Identity page, scroll down:

1. Find **Services** and the entry for **Git Gateway**
2. Click **Enable Git Gateway**

If this is off, the editor loads but won't save. It's the most common thing
people miss.

### 3.4 Invite yourself
1. Go to the **Identity** tab at the top of your site's dashboard
2. Click **Invite users**
3. Type your email address, click **Send**
4. Check your inbox — **look in spam**, it often lands there
5. Open the email, click **Accept the invite**, and set a password

---

# PART 4 — Editing your portfolio

Go to your site address with `/admin` on the end:

`yoursite.netlify.app/admin`

Log in with the email and password you just set.

### Adding a project
1. Click **Portfolio** in the sidebar, then **Projects**
2. Scroll to the bottom of the list, click **Add Project**
3. Fill in what you want:
   - **Title** — the project name
   - **Section** — Branding, Digital & Print, or Product Design
   - **Case number** — three digits, and it must be different from every
     other project (006, 007, and so on)
   - **Cover image** — click, then upload from your computer
   - **The write-up** — your case study. There's a toolbar for headings,
     bold, lists, quotes and images, like any normal editor.
   - **Image gallery** — add as many images as you want, each with a caption
4. Click **Publish** in the top-right → **Publish now**

Wait about a minute, then refresh your site. It's there.

### Other things you can do
- **Edit** — click any project in the list, change it, Publish
- **Reorder** — drag rows up and down; that's the order they appear
- **Delete** — use the row's menu
- **Change a card's size** — the Card size option makes a project take up
  more room in the grid

---

# If something goes wrong

**The /admin page is blank or won't log me in**
Git Gateway isn't enabled. Go back to Part 3.3.

**I never got the invite email**
Check spam. If it's not there, Netlify → Identity → Invite users, try again.

**I published but the site looks the same**
Give it a minute, then hard-refresh: `Ctrl+Shift+R` on Windows,
`Cmd+Shift+R` on Mac.

**My images are huge and the site is slow**
Resize covers to around 1200px wide before uploading. Anything from a camera
or Figma export is usually far bigger than a web page needs.

**I broke something and want to undo it**
Nothing is ever lost. GitHub → your repo → **Commits** shows every change,
and you can go back to any earlier version.

---

# One last thing: the contact form

The "Work with Me" form doesn't send anywhere yet. To get messages by email:

1. Go to **formspree.io**, sign up free, create a form
2. Copy the address it gives you — it looks like
   `https://formspree.io/f/abcdwxyz`
3. In GitHub, open `index.html`, click the pencil icon to edit
4. Use `Ctrl+F` to find `data-endpoint=""`
5. Paste your address between the quote marks
6. Click **Commit changes**

Messages will then arrive in your inbox.
