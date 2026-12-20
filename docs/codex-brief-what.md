# Codex brief: finish the "What you're looking at" page

**Feeds:** pop-up 1 (spring 2027). A first-time diner should understand every Indian thing at Swamy's in under a minute.
**Repo:** amruthanshs/eat.swamys (static HTML on GitHub Pages, no build step).
**Branch:** `claude/what-youre-looking-at` (draft PR #11). Commit on that branch. Don't push to `main`, don't force-push, and don't merge. Amruth merges on his own yes.

## What already exists
- `what.html` is a working draft with a hero, six cards (Sher, masala chai, Parle-G, paneer, heat scale, muggulu) and a footer.
- It is set to `noindex` and is not linked from anywhere. Keep it that way until Amruth says go.
- Copy the styles and the page shell from `join.html` (same fonts, colours and nav). Don't add frameworks, build tools or outside scripts.

## Your task
1. **Add one picture per card.**
   - Use real photos only, from the repo or from files Amruth hands you.
   - Where there's no photo yet, use a simple line drawing or a dashed placeholder box labelled "photo to come".
   - Never use AI-made food photos.
   - Use webp, 600px wide at most, with `width`/`height` set, `loading="lazy"` and alt text that says what's in the picture.
2. **Add a pronunciation button** to each "Say:" line. It should play nothing until clicked, and should run on the browser's built-in `speechSynthesis`, with no outside service. It needs a visible focus state and `aria-label="Hear it"`.
3. **Add a short "Ask us" line at the bottom:** "See something here we didn't explain? Ask whoever's at the counter." No forms, no data collection.
4. **Keep the six cards' words exactly as they are.** If a sentence looks wrong, list it in the PR description instead of changing it. The Telugu words are on hold until Amruth's parents check them.

## Rules
- Never state pay terms, prices or dates that aren't already on the site.
- Use no customer data and no tracking.
- Plain HTML and CSS, plus at most about 20 lines of inline JS.
- Brand colours are the `:root` tokens in `join.html`. Black is for thin outlines only.

## Done when
- [ ] `what.html` has no sideways scroll at 390px and 1280px wide (check with Playwright or browser dev tools).
- [ ] Text contrast is at least 4.5:1, every image has alt text, every button can be reached with the keyboard, and headings go in order.
- [ ] The page still has `noindex` and nothing links to it.
- [ ] The PR description lists what changed, includes screenshots at 390px and 1280px, and lists any wording you'd question.

Claude reviews the PR against this list. Amruth gives the final yes.
