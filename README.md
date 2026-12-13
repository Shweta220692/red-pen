# Red Pen: Out-edit the AI
![Red Pen game screenshot showing a flagged sentence in an AI-written draft](screenshot.png.png)



A small browser game for editors. An AI wrote the draft. You hold the red pen and catch what it got wrong: made-up statistics, wrong product names, fake urgency, maths errors, banned phrases and claims the brief never supported.

**Play it:** https://Shweta220692.github.io/red-pen/

## Why I built it

AI drafts fast and sounds confident. The real skill now is knowing when a sentence is wrong. This game turns the editorial checks I run daily as a content strategist (source verification, brand and claim governance, voice) into something you can play in five minutes.

## How it works

- 5 rounds, each with a brief, house rules and a short AI-written draft
- 15 planted mistakes across 13 categories
- +10 for each catch, -5 for each wrongly flagged sentence
- Ranks from "Overconfident Robot" to "The Sharp Red Pen"

## Built with

Plain HTML, CSS and JavaScript in a single file. No frameworks, no tracking, no server. Hosted free on GitHub Pages. Built with AI assistance (Claude), with the editorial scenarios and rules designed by me.

## Add your own rounds

Open `index.html` and find the `ROUNDS` list near the top of the script. Each round has a brief, rules and sentences; add `err: { type, why }` to any sentence with a planted mistake.

## Author

Shweta Bhatia, Content Strategist | Prompt Engineer | Brand Strategist
