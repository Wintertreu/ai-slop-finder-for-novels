# The AI Slop Finder for Novel Writers

**It marks the sentences that sound like AI. You decide what stays. By [Joanna Winter](https://joanna-winter.com).**

Most tools against AI slop find a pattern and fix it for you. That works nicely for an email. In a novel, the AI has just rewritten your heroine, and nobody asked her.

The AI Slop Finder only marks. It quotes the sentence, names the pattern and asks you a question about your story. Then it waits.

## Who it's for

**Novel writers.** It's made for scenes, chapters, dialogue and plot. Emails, blog posts and essays need something else, and there are good tools for those.

**It saves you time when you edit.** You don't have to hunt through every chapter for the same habits, because the list is ready when you sit down with your red pencil.

**It doesn't replace good writing.** You still need a story worth telling, characters who want something, and an author voice of your own. A chapter with no AI-isms in it can still be boring. (Sorry.)

## What it looks like

A typical AI paragraph:

> Her heart hammered against her ribs. It wasn't fear. It was recognition. She was tired, angry and alone, and in that moment she understood that some doors are better left closed.

What you get back:

| # | Marked | Pattern | Question for you |
|---|---|---|---|
| 1 | "Her heart hammered against her ribs." | Bodies acting alone | What does she do with her hands while this is going on? |
| 2 | "It wasn't fear. It was recognition." | Not this, but that | Did anyone think it was fear? Is she fooling herself? |
| 3 | "tired, angry and alone" | Threes | Which of the three matters in this scene? |
| 4 | "some doors are better left closed" | Lesson at the end | Would she think this now, or is it the narrator talking? |

Maybe number 2 stays, because your heroine is lying to herself and your reader knows it. The AI can't know that. You do.

## What it marks

- **Rhythm:** same opening, threes, choppy sentences, even paragraphs, pet words
- **Imagery:** comparisons nobody can picture, piled-up imagery, pseudo-specificity ("His silence had the exact weight of a Tuesday")
- **Meaning:** the feeling named twice, the lesson at the end, the point made again, not this but that, the explained joke
- **Dialogue and bodies:** AI ping pong, bodies acting alone
- **Story:** the fight settled by a fact, convenient weather, a turning point only one of them pays for, the problem solved on arrival, calm explainers

Most lists stop at the wording. The story marks are for the snowstorm that turns up exactly when your couple needs a reason to stay.

None of these is a sin. Dickens would fail this list in the first sentence of *A Tale of Two Cities*. The difference is that he did it on purpose. Know the rules so you can break them.

## The keep list

This is why it gets better the longer you use it.

When you keep a sentence, The AI Slop Finder asks one more question: just here, or always? "Just here" keeps the sentence and nothing else. "Always" means the habit is part of how your character talks or tells the story, so it goes on a short list with your reason:

```
Not this, but that | Clara, narrator | she lies to herself about Tom | chapter 2
Threes | Tom | he counts when he's nervous | chapter 4
```

Paste it in with your next chapter. The AI Slop Finder stops marking those habits for those characters, and it speaks up if Tom suddenly counts on every page. The list belongs to you and works in any AI.

## How to use it

**In any chat (ChatGPT, Claude, Gemini or the writing AI you use)**

1. Copy the whole prompt from [`ai-slop-finder-prompt.txt`](ai-slop-finder-prompt.txt). On GitHub, the copy button sits at the top right of the file.
2. Paste your chapter at the bottom and send it. One chapter at a time works best.
3. Answer the three questions. If you're in a hurry, type "just mark it."
4. Tell it which numbers stay, just here or always, and which ones you'd like options for.
5. Save the keep list it gives you, and paste it in with the next chapter.

**As a skill in Claude**

Download [`skill/ai-slop-finder-for-novels/SKILL.md`](skill/ai-slop-finder-for-novels/SKILL.md), put it in a folder named `ai-slop-finder-for-novels`, and add it under your Claude skills. Then ask for "a slop check" on your chapter.

## What it doesn't do

- It doesn't tell you whether a text was written by AI. Please don't use it on other authors' books.
- It doesn't rewrite anything you haven't asked about.
- It doesn't catch everything, and it will sometimes mark a sentence you love. Keep the sentence.

If your trouble is dialogue, try [The Anti-Ping-Pong Superprompt](https://github.com/Wintertreu/anti-ping-pong), which is free, too.

## License

Free to use and share. You may use the prompt and skill to create and edit your own writing, including work you publish commercially. You may share them for free if you credit Joanna Winter. You may not sell them or include them in a paid product, such as a plugin, bot, skill or prompt collection. See [LICENSE](LICENSE).
