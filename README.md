# Hi, I’m Hossein

**Full-stack developer in Metro Vancouver, Canada** · [LinkedIn](https://www.linkedin.com/in/hossein-sakkaki/) · [LITCore Software](https://litcoresoftware.com/) · [TownLIT](https://townlit.com/)

I started building TownLIT in 2022 with Python and Django. Today I work on the web app, the native iOS and Android apps, and the servers behind them. I like being able to follow a problem from a tap on a phone all the way to the database.

Before I wrote software, I worked in sales and operations. That still shapes how I build tools at LITCore Software. One question I like to ask is **“If the person who usually handles this is away, what does their teammate need to pick up where they left off?”**

## [Shift Notes](https://github.com/hossein-sakkaki/shift-notes) · A small project you can run

Imagine leaving a note for the next shift. You hit Send, the server saves it, and the Wi-Fi drops before you get a reply. You refresh the page and try again. How many notes will your teammate see?

Start with [the browser test](https://github.com/hossein-sakkaki/shift-notes/blob/main/tests/reload.py). It deliberately drops the reply and reloads the tab. The retry uses the original ID, so the next shift sees **one note**.

| Follow the request | What to look for |
| --- | --- |
| [Django API](https://github.com/hossein-sakkaki/shift-notes/blob/main/board/services.py) | A repeat request returns the saved note. A different message with the same ID gets rejected. |
| [Celery and WebSockets](https://github.com/hossein-sakkaki/shift-notes/blob/main/board/tasks.py) | A worker prepares the preview after the write commits and lets connected browsers know when to refresh. |
| [SwiftUI](https://github.com/hossein-sakkaki/shift-notes/blob/main/ios/NotesModel.swift) and [Kotlin / Compose](https://github.com/hossein-sakkaki/shift-notes/blob/main/android/app/src/main/java/demo/notes/BoardViewModel.kt) | Both readers keep the last handoff visible if a refresh fails. |

[See the iOS, Android and Docker test results](https://github.com/hossein-sakkaki/shift-notes/actions/runs/52568004472) · [Run it locally](https://github.com/hossein-sakkaki/shift-notes#run-locally)

## Tools I use

- **Backend** · Python, Django REST Framework, MySQL, Redis, Celery, Django Channels
- **Web and mobile** · TypeScript, React, Next.js, Swift, SwiftUI, Kotlin, Jetpack Compose
- **Infrastructure** · Linux, NGINX, Docker, AWS, GitHub Actions
