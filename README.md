# lifecell tariff finder bot

A Telegram bot that helps people choose a mobile tariff from the Ukrainian operator lifecell. We built it for the Game of Teens 2023 competition. The bot speaks Ukrainian.

This is a student project, not an official lifecell service. The tariff list dates from 2023.

## How it works

Send `/start`, then choose one of two buttons:

- **Підібрати оптимальний тариф** (find the best tariff) starts a short quiz.
- **Створити свій** (create your own) links to lifecell's own tariff builder.

The quiz has up to five yes-or-no style questions:

1. Is your budget limited?
2. Do you use the internet often?
3. How often do you make phone calls?
4. Do you want a shared tariff?
5. Do you use SMS?

After each answer the bot drops the tariffs that do not match. It stops as soon as one is left. If an answer would leave none, the bot shows the matches from the step before. Each result has a picture and a link to the tariff page.

`/authors` shows the team.

## Run it

You need Python 3.10 or newer and a bot token from [@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/nn1rae/GameOFTeens2023_PYTHON.git
cd GameOFTeens2023_PYTHON
python3 -m pip install -r requirements.txt
```

In `main.py`, replace `"TOKEN"` with your bot token. Do not commit the change. Then start the bot:

```bash
python3 main.py
```

## Change the tariffs

Tariffs are in the `tariffs` list at the top of `main.py`. Each one has a name, a URL, an image from `img/` and a list of letters that match the quiz answers:

| Question | First answer | Second answer |
|---|---|---|
| Limited budget | `a` yes | `b` no |
| Frequent internet use | `d` yes | `c` no |
| Phone calls | `f` often | `e` not often |
| Shared tariff | `g` yes | `h` no |
| SMS | `i` yes | `j` no |
