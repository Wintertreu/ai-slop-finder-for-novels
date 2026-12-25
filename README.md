# The AI Slop Finder for Novel Writers

**It marks the sentences that sound like AI. You decide what stays. By [Joanna Winter](https://joanna-winter.com).**

A prompt you copy into ChatGPT, Claude or the AI you use, together with your chapter.

Most tools against AI slop find a pattern and rewrite the sentence. In a novel, that can change a character or the author voice. The AI Slop Finder only marks. It quotes the sentence, names the pattern and asks you a question about your story. Nothing is rewritten unless you ask for it.

## Who it's for

**Novel writers.** It's made for scenes, chapters, dialogue and plot. It isn't meant for emails, blog posts or essays.

**It saves you time when you edit.** You don't have to hunt through every chapter for the same habits, because you get a list of them with every chapter.

## Why a novel needs its own prompt

In a novel, a repeated word or an exaggeration can belong to a character. A prompt for general writing may remove it like any other pattern. Some patterns also sit in the plot instead of the sentences, and a prompt for general writing isn't made to look for them.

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

Any of these can stay. If the heroine is lying to herself, for example, number 2 may be exactly right. The AI doesn't know that, so the decision is yours.

## What it finds

**Rhythm**

- Three or more sentences in a row with the same opening
- Lists of three that keep coming back
- Runs of choppy sentences
- Paragraphs of the same length
- Pet words, numbers and phrases

**Imagery**

- Comparisons nobody can picture
- Several images piled up for one thing
- Pseudo-specificity: details that sound precise but show nothing

**Meaning**

- A feeling that is shown and then named
- A lesson at the end of a scene or paragraph
- A point that is made again in other words
- One feeling denied to announce another: "It wasn't fear. It was recognition."
- A joke that gets explained

**Dialogue and bodies**

- AI ping pong: characters who throw each other's words back
- Body parts that act on their own

**Story**

- A fight that ends because somebody produces a fact
- A storm or a coincidence in place of a character's decision
- A turning point that costs only one of the two something
- A problem that is solved in the scene where it appears
- People who calmly explain their feelings in a crisis

None of these patterns is a mistake in itself. Writers use all of them on purpose. The marks show you where to check whether you chose the pattern.

## The keep list

It gets better the longer you use it. An AI needs context to judge a sentence in a novel, and your keep list gives it that context: which habits belong to which character, and why. The list grows with every chapter, so fewer of your own choices get marked.

When you keep a sentence, The AI Slop Finder asks one more question: just here, or always? "Just here" keeps the sentence and nothing else. "Always" means the habit is part of how your character talks or tells the story, so it goes on a short list with your reason:

```
Not this, but that: "It wasn't love. It was gratitude." | Clara, narrator | she lies to herself about Tom | chapter 2
Threes: "Keys, phone, wallet." | Tom | he counts when he's nervous | chapter 4
```

Paste it in with your next chapter. The AI Slop Finder stops marking those habits for those characters, and it tells you if a kept habit suddenly appears much more often. The list belongs to you and works in any AI.

## How to use it

**In any chat (ChatGPT, Claude, Gemini or the writing AI you use)**

1. Copy the whole prompt from [`ai-slop-finder-prompt.txt`](ai-slop-finder-prompt.txt). On GitHub, the copy button sits at the top right of the file.
2. Paste your chapter at the bottom and send it. One chapter at a time works best.
3. Answer the three questions. If you're in a hurry, type "just mark it."
4. Tell it which numbers stay, just here or always, and which ones you'd like options for.
5. Save the keep list it gives you, and paste it in with the next chapter.

**As a skill in Claude**

With the skill, you don't have to paste the prompt every time. Download [`skill/ai-slop-finder-for-novels/SKILL.md`](skill/ai-slop-finder-for-novels/SKILL.md), put it in a folder named `ai-slop-finder-for-novels`, and add it under your Claude skills. Then ask for "a slop check" and add your chapter and your keep list.

**In Grok Bot**

If you have access to Grok Bot, [open the template](https://x.ai/bot/aO49_RVnLMjsefZtuBnZ5) and select **Add to Grok Bot** to install your own copy. Attach your text and tell the bot how you'd like to work.

Use **Interactive Editing** to work through a chapter with the bot. For several chapters or a whole manuscript, choose **Manuscript Review**. The bot collects its questions as it reads so you can go through them afterwards.

**With your ChatGPT dot**

[Copy the setup message](https://wintertreu.github.io/ai-slop-finder-for-novels/#chatgpt-dot) and send it to [your dot](https://chatgpt.com/dots). If your dot can’t open the link in the message, download [`ai-slop-finder-dot.txt`](ai-slop-finder-dot.txt) and attach the file instead.

Attach your scene or chapter for **Interactive Editing**. You can discuss each mark and decide what stays. For several chapters or a whole book, choose **Manuscript Review**. Your dot collects its questions in a report so you can answer them afterwards.

In both modes, your dot checks each quotation and its location, looks for explanations in the surrounding text and gives a total only when it has counted every occurrence. Your manuscript stays unchanged.

## What it doesn't do

- It doesn't tell you whether a text was written by AI.
- It doesn't rewrite anything you haven't asked about.
- It doesn't catch everything, and it will sometimes mark a sentence that is fine as it is.

If your trouble is dialogue, try [The Anti-Ping-Pong Superprompt](https://github.com/Wintertreu/anti-ping-pong), which is free, too.

## License

Free to use and share. This covers the prompt, the Claude skill, the ChatGPT dot instructions and the Grok Bot template. You may use them to create and edit your own writing, including work you publish commercially. You may share them for free if you credit Joanna Winter. You may not sell them or include them in a paid product, such as a plugin, bot, skill or prompt collection. See [LICENSE](LICENSE).
