<img src="banner.svg" width="100%" alt="Claire Boon. I build full-stack web apps, machine learning models and 3D worlds.">

## Hi, I'm Claire 👋

I study Data Science and Economics at NTU in Singapore, and I learn by building. I like owning a project from end to end, from the data and the model underneath to the screen someone ends up using.

My projects tend to outgrow the question that started them. I wanted to know if company news tells you anything useful about a stock, so Settle started with a simple question: does news change how risky a stock is? Price direction turned out to be close to a coin flip, but risk is something you can forecast, and Settle is now a live web app that does it for 500+ US stocks. Kindred began as an idea my team ran out of time to build at the WIT Beyond Binary Hackathon. I couldn't let it go, so I kept building it on my own, and it has grown into a 3D game with its own backend, art pipeline and 640+ tests.

I usually have the next project half-planned before the current one ships, and hackathons are where I try those ideas quickly with people who think differently from me. Right now I'm working out how Kindred's journal companion can understand someone's feelings with less help from an LLM, using ideas from behavioural economics and cognitive psychology.

## What I've built

### [Kindred](https://github.com/clairecwn/Kindred)
`React` `three.js` `Supabase` `Blender`

A cozy 3D life-sim for quieter kids. Players build their own island, explore a town with other players at their own pace, and talk through their day with a journal companion.

<details>
<summary>How it's built</summary>
<br>

- A React and Vite frontend with three.js scenes for the island and the town. Every world, character and item is modelled in Blender, and Python scripts export them as glTF for the game to load.
- A Supabase backend with migrations, row-level security and an authenticated Edge Function.
- A journal companion that picks each reply through a dialogue policy I designed, then checks the draft and rejects anything not grounded in what the player actually wrote. Crisis detection runs before any ordinary reply, and 640+ automated tests cover the companion's behaviour.

</details>

### [Settle](https://github.com/clairecwn/StockPredictionModel)
`Python` `LightGBM` `GitHub Actions` `Cloudflare Workers`

Forecasts how much a US stock is likely to swing in the four weeks after company news, and turns that into a buy-or-wait call and a position size. Settle logs its forecasts before the outcome is known, then scores them 20 trading days later, so the results can't be tuned after the fact. [Try the live app →](https://clairecwn.github.io/StockPredictionModel/)

<details>
<summary>How it's built</summary>
<br>

- Trained on 317,041 news events across 3,400 US stocks from 2001 to 2025, and tested only on later years the model never saw, with a 120-day gap so no outcome leaks into training.
- Volatility forecasts beat the standard HAR benchmark in 99% of test months. Price direction came out at 51%.
- GitHub Actions rebuilds the app before the US market opens and after it closes, and a Cloudflare Worker serves live prices.

</details>

### [NanoGPT Maths Solver](https://github.com/clairecwn/SC3000_NanoGPT)
`PyTorch`

Teaches a small GPT model arithmetic and algebra with Direct Preference Optimization on 100,000 preference pairs.

<details>
<summary>How it went</summary>
<br>

Accuracy on 180 unseen questions went from 41% to 100% once I worked out why the model was learning so slowly and retuned the learning rate.

</details>

## Hackathons

| Event | What happened |
| --- | --- |
| WIT Beyond Binary 2026 | Where Kindred started. We ran out of time before building much, so I kept going after the deadline. |
| Intuition v12 | [Predictive Hints](https://github.com/cxthia/Bo-s-Angels), a Chrome extension that guesses which button someone with tremors is reaching for and lets them click it with a number key. |
| TikTok TechJam 2026 | [Attune](https://github.com/alow023/minions-tiktok), a chat-based shopping assistant. I wrote the semantic search over a 50,000-item catalogue, and our official score went from 0.107 to 0.921. |

## Work

As a data science and AI engineering intern at the Department of Statistics Singapore, I built Python tools that use an LLM to draft quarterly reports on Singapore's external position. Every figure in a draft is checked against the source data, and any draft that fails goes to a fallback generator, which kept narrative accuracy at 98%.

## Tools I reach for

<img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,js,ts,react,vite,threejs,blender,supabase,postgres,cloudflare,githubactions,git&perline=14" alt="Python, PyTorch, scikit-learn, JavaScript, TypeScript, React, Vite, three.js, Blender, Supabase, PostgreSQL, Cloudflare, GitHub Actions, Git">

## Say hi

Always up for talking about a project or teaming up for the next hackathon.
[clairecwn05@gmail.com](mailto:clairecwn05@gmail.com) · [LinkedIn](https://www.linkedin.com/in/clairewanni/)
