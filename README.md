# Project tracker

A simple tracker for your projects. Each project is a row, and its marker moves left to right through three phases: **Yet to start**, **In progress** and **Done**.

- Every project gets its own ID (PRJ-0001, PRJ-0002, …). An ID is never reused, even after a project is deleted.
- Each row shows the owner, the person handling it (resource), the target date, and whether it is outsourced to an agency.
- Overdue projects are flagged red, and projects due within 7 days are flagged amber.
- Search, filter by owner or sourcing, show overdue only, group by sourcing, and sort by date, ID or phase.
- "In progress" has a work-in-progress limit of 5. You get a warning when you go over it.

The whole app is one file, `index.html`. There is no server and nothing to install.

## Put it online with GitHub Pages

You only do this once.

1. Open this repository on GitHub.
2. GitHub Pages is free for **public** repositories. If this repository is private and you're on a free GitHub plan, make it public first: **Settings → General**, scroll to **Danger Zone**, click **Change visibility**, and choose **Public**. Only the app's code becomes visible. Your projects are never stored in the repository (see below).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Set **Branch** to **main** and the folder to **/ (root)**, then click **Save**.
6. Wait a minute or two, then refresh the page. GitHub shows your link at the top, something like `https://jitendracvs2002.github.io/project-tracker/`.

Open that link and bookmark it. Any change you push to `main` goes live on its own within a minute or two.

## Where your projects are saved

Your projects are saved **in your web browser** on the computer you use, not on GitHub and not on a server. This means:

- They stay there when you close the tab or restart the computer.
- Another computer, another browser, or another person will see an empty tracker.
- Clearing your browser's history and site data, or using a private window, can erase them.

So **click Export now and then** to download a backup file (`projects-YYYY-MM-DD.json`). To move your projects to another computer or browser, click **Export** on the old one, then **Import** on the new one and choose that file.

Import **replaces** everything currently in the tracker. If you import by mistake, click **Undo** in the message that appears.

## How to use it

- **Add a project:** click **+ New project** and fill in the form. The ID is assigned when you save.
- **Change its phase:** drag the marker along its row, click the dot of the phase you want, or click the marker and press ← or →.
- **Edit or delete:** click the project's name or details. To delete, click **Delete** twice. You can undo a delete straight away.

## Want everyone to share one tracker later?

Because GitHub Pages only serves files, each browser keeps its own copy. If your team needs to see and edit the same list, the app can be connected to a free hosted database (such as Supabase or Firebase) later. Ask for that when you need it.

## Try it on your computer

Download `index.html` and open it in your browser. It works the same way.
