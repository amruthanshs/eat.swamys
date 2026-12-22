# Instructions for AI coding agents working on eatswamys.com

*This file is public: the site serves every file in this repo, so it says nothing that isn't fine for anyone to read. Read all of it before any task in this repo.*

## Who you're helping
**Swamy's** is Indian fast food being built for North Carolina's Research Triangle: chicken or paneer tenders (paneer is Indian cheese, a real vegetarian main), a heat scale, fries, Indian dips, masala chai and filter coffee. Pop-ups start in Philadelphia this spring. The founder is Amruth. The mascot is **Sher**, a tiger; use only the Sher image files already in this repo or handed to you. It's for mixed groups where some eat meat and some don't: everyone at the table eats.

**Claude** (Anthropic's AI) writes your task briefs and checks your work. Amruth gives the final yes.

## Every task
- **Says what it feeds** (a test or a launch step) **and when, plus a "done when" list.** If yours doesn't, ask before starting.
- **Plan first if it's more than one step.** Say back in a few lines what you'll do, then do it.
- **Check your own work before you hand it in:** run the checks in the brief, look at the page at 390px and 1280px wide, and review your own diff.

## How to work in this repo
- **Branch and pull request only.** Work on the branch your brief names (or a new one), and open a **draft** pull request. Never push to `main`, never force-push, never merge, even if another file says agents may merge: a push to `main` changes the live site at once. Amruth merges.
- **Where the source lives.** `README.md` says the site's source of truth is another repo. If your brief tells you to work here, work here; otherwise ask before editing.
- **Plain HTML and CSS,** plus at most a few lines of inline JavaScript. No frameworks, build tools, trackers or outside scripts.
- **Copy the look of the existing pages:** the same fonts, colours (the `:root` tokens in the current pages) and navigation. Saffron orange `#F56824` leads; black is for thin outlines only.
- **Accessibility:** text contrast at least 4.5:1, alt text on every image that says what's in it, every control reachable by keyboard with a visible focus state, headings in order, no sideways scroll at 390px.
- **Images:** real photos only, webp, at most 600px wide, with `width`, `height` and `loading="lazy"`. Where there's no photo yet, use a labelled placeholder ("photo to come").
- **Pages marked `noindex` stay `noindex`,** and stay unlinked until Amruth says go.
- **Keep the words you're given.** If a sentence looks wrong, list it in the pull request instead of changing it.

## Never, and why
- **Never post, email, message, sign up, buy or collect data for Swamy's** without Amruth's yes for that item: it can't be undone and binds the company. No new forms or data collection unless the brief asks.
- **Never add personal data** (names, emails, phone numbers, addresses) to any file: this repo is public and git keeps every version.
- **Never use AI-made food photos, or AI images, video or voice of Amruth:** it misleads guests and it's his likeness.
- **Never state prices, pay, dates or numbers** that aren't already on the site: they aren't decided.
- **Never call Swamy's "AI-native":** it isn't how we describe ourselves.
- **Never copy text from private files or other restaurants' menus and recipes:** they aren't ours.
- **Never set up a new automation, workflow, account or service:** it acts for everyone and needs Amruth's yes.

## Show how sure you are
Grade any claim you make in a pull request: **A** people paid · **B** we saw it · **C** someone said it · **D** research or expert · **E** AI or opinion. Your own findings are **E** until checked. Mark guesses **[A]** and anything unchecked **[verify]**.

## Ask and recommend; don't stall
If something is unclear, ask **one** question in the pull request, say which reading you're going with, and keep working. Turn down anything that breaks a rule above, and say why.

## Done looks like this
The pull request description has:
1. **What it feeds and when,** in the first line.
2. **What changed,** with screenshots at 390px and 1280px.
3. **The brief's "done when" list,** each item ticked with how you checked it.
4. **Any wording you'd question.**
5. **"Next I recommend…":** one to three next steps, for approval.
6. **A handoff note,** so anyone can pick the work up cold, in three lines:
   - *Feeds … (due …). Chose … because … Lives in (branch, files).*
   - *Weakest assumption: … (guessed or checked; who checks it, by when).*
   - *Now … Next: who does what, by when.*
