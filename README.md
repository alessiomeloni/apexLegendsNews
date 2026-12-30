# apexLegendsNews

> Fresh Apex Legends news, straight to Telegram.

A bot that reads the news on everyeye.it and posts them on a channel, so you do not have to open a browser like an animal.

The plan is written in Italian at the end of the file, step by step, like a shopping list. It is the best documentation of this project.

## Try it

Put your bot token in `popularizer.py`, then send `/start` to the bot.

```sh
uv run --no-project --python 3.11 --with-requirements requirements.txt popularizer.py
```

The best part: in 2026 the scraper still finds titles and articles with the selectors of 2019.

## What changed since then

- The image now comes from the `og:image` tag, because the site changed its page. One line.
- I added `requirements.txt`.

The first commit is the code as I wrote it, without keys and personal data. The second commit is the small push that it needed to start again.

## Vintage code, handle with care

I wrote this in 2019, when I was a kid with a lot of enthusiasm and very little experience.
No AI, no autocomplete that thinks for you: only me, a search engine and too many `print()`.

It is not perfect. There are strange names, brave decisions and comments that I would not write today.
But every line was typed by hand, and today almost nobody does that anymore.
So I keep it like an old vinyl record: it crackles a bit, and that is why it is beautiful.
