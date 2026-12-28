# Tessera

Tessera is a desktop program for Windows and Mac. It gives you many separate browsers in one window, and does repeated work in them for you.

**[Download the latest version](https://github.com/veerahulverma/tessera-releases/releases/latest)** · **[Documentation: every option explained](DOCUMENTATION.md)**

![The list of profiles. Each one is a browser of its own, with its connection, address and location](images/profiles.png)

*The pictures show made-up example data.*

## What it does

| | |
| --- | --- |
| [**Profiles**](#profiles) | Separate browsers, each with its own cookies, sign-ins, history and downloads |
| [**Proxies**](#proxies) | A connection of its own for each profile, tested automatically |
| [**Extensions**](#extensions) | Add a Chrome extension once, and turn it on in the profiles that should have it |
| [**Workflows**](#workflows) | Draw the steps of a job, without code, and get the data back |
| [**Scripts**](#scripts) | The same in JavaScript or TypeScript |
| [**Schedules and runs**](#schedules-and-runs) | Start jobs at a set time, and see what each one did |
| [**AI agents**](#ai-agents) | Describe a job in your own words, and an AI builds the workflow |
| [**API**](#api) | Your other programs run a workflow and get its data |
| [**Your own domain**](#use-it-from-anywhere) | Manage everything from any browser, anywhere |
| [**Users**](#users) | Give other people a sign-in, with only the permissions you choose |
| [**Backups**](#backups) | Everything in one encrypted file, also to move to another computer |

## Download and start

Get one file from the [latest release](https://github.com/veerahulverma/tessera-releases/releases/latest):

| File | For | What it does |
| --- | --- | --- |
| `Tessera-Portable-….zip` | Windows | Runs without installing. Good for trying it first |
| `Tessera-Setup-….exe` | Windows | Installs it for your Windows account, and can update itself |
| `Tessera-…-Mac.dmg` | Mac with macOS 13 or newer | One file for processors from Apple and from Intel |

You need no other software. Profiles open in the Google Chrome of your computer. If you have none, Tessera offers to download a browser with one click.

**Windows, without installing:** extract the zip to a folder and open `Tessera.exe`. Its data stays in the folder `Data` next to it. To remove Tessera, close it and delete the folder.

**Windows, installed:** open the setup file. Windows can warn about an unknown publisher, because the program has no paid certificate yet. Choose **More info**, then **Run anyway**.

**Mac:** open the file and drag Tessera to **Applications**. The first time, macOS says that it cannot check Tessera, because the program has no paid certificate from Apple yet. Choose **Done**, open **System Settings, Privacy & Security**, scroll down and choose **Open Anyway**. You do this once, and not again after an update in Tessera.

### Your first five minutes

1. Choose **New profile**, give it a name and choose **Create profile**.
2. Press **Launch**. A browser of its own opens. Sign in to a website there, and it stays signed in only in this profile.
3. Open **Workflows**, **New workflow**. Add **Go to address** and **Read data**, and fill in their fields.
4. Press **Save and run**. The data is under **Result**.

## Profiles

A profile is a browser of its own. Websites in one profile see nothing of the others, so you can be signed in to the same website with several accounts of yours at once.

![Creating a profile: name, tags, start page and color, and on the left the connection, extensions, device and region, and privacy](images/new-profile.png)

For each profile you can choose:

- **General**: name, tags, start page, notes, and a color that the browser window has too.
- **Connection**: your own internet connection, or a proxy.
- **Extensions**: which ones this profile has.
- **Device and region**: a phone or tablet for testing, window size, user agent, language, time zone and location.
- **Privacy**: third-party cookies, HTTPS only, Do Not Track, WebRTC, camera, microphone and notifications.

You can search and filter profiles, change or start several at once, and export and import them. Only open profiles use memory.

**A normal Chrome window.** Every new profile has the Tessera extension turned on. Workflows and scripts then run in a normal Chrome window that is not controlled from outside. If you turn it off, or use an AI agent, Tessera controls the browser, and websites can see that.

## Proxies

Paste your proxies into **Settings, Proxies**, one per line, with the username and password. Tessera tests them at once and shows the address and location that websites see.

![Working proxies with address, location and speed, and below them the ones that do not work, with the reason](images/proxies.png)

- HTTP, HTTPS, SOCKS4 and SOCKS5.
- Tests repeat by themselves, every 5 minutes to 24 hours.
- A proxy that stops working moves to **Not working**, with the reason. When it works again, it moves back by itself.
- **If a proxy fails, the pages of its profile do not load.** Tessera never uses your own connection instead.

## Extensions

Add an extension once in **Settings, Extensions**: paste its address in the Chrome Web Store, or choose a file or folder. Tessera shows what it can do before it is added. Then turn on as many as you like in each profile.

## Workflows

A workflow does a job in the browser, step by step. Add steps, connect them, and press **Run**. You see what it does, and the data comes back when it is finished.

![A workflow that reads the open orders of a shop: the steps in the middle, the settings of a step on the right, and the log and the result below](images/workflow.png)

| Steps | What they do |
| --- | --- |
| **Browser** | Open pages, click, type, choose, upload and download files, answer pop-ups, wait, switch tabs |
| **Data on the page** | Read texts, lists and tables, take screenshots, save tables as files |
| **Data behind the page** | The data a website sends to its page, all cookies (HttpOnly too), local and session storage, network log, console, WebSocket messages |
| **Flow** | Conditions, loops, and asking you before it goes on |
| **More** | Your own JavaScript, API requests, plugins |

- To choose an element, press **Pick** and click it in the browser.
- Every step saves what it finds under a name. Later steps use it as `{{name}}`.
- Run it in a window that you can watch, or without a window in the background.
- Passwords are stored encrypted as secret values, and hidden in logs and results.

## Scripts

If you like to write code, do the same in JavaScript or TypeScript:

```ts
await page.goto('https://shop.example.com/orders')
const orders = await page.extract('.order', { number: '.number', name: '.name', total: '.total' })
log('Found', orders.length)
return orders
```

The editor has a reference of all functions and keeps earlier versions. A script can use only what you allow: clicking, files, cookies, JavaScript in pages and API requests are separate permissions. Each can also be set to **Ask me**.

## Schedules and runs

**Schedules** start a workflow or script once, daily, weekly, monthly or by a cron expression, in as many profiles as you like. Tessera has to be running for this. An installed copy starts with your computer, and can keep running after you close the window.

**Runs** lists everything that ran, with its log, its result and its files. **Run again** repeats it.

## AI agents

Say what you need. The AI looks at the page, builds the workflow and saves it. You can then change it, run it and schedule it, without the AI.

![A chat: the user asks for the open orders every morning, the AI opens the page and saves a finished workflow](images/ai-agent.png)

There are two ways:

- **Chat in Tessera** with Claude, OpenAI, Gemini, a model on your own computer (Ollama, LM Studio), or any service with an OpenAI-compatible API. You use your own key.
- **Connect the agent you already have** by MCP, such as Claude Code. Tessera shows the command to copy:

  ```text
  claude mcp add --transport http tessera http://127.0.0.1:47831/mcp --header "Authorization: Bearer YOUR_TOKEN"
  ```

You stay in control. An agent uses only the profiles you give it, and it asks you before it clicks, types or runs something, unless you allow that. **Stop all agents** pauses all of them at once.

## API

Any program can send the ID of a workflow or script. Tessera runs it in a profile and answers with the data.

![An example that is ready to copy, for PowerShell, cURL, JavaScript and Python](images/api.png)

1. Create a key in **Settings, API**.
2. Choose **Show an example**, and copy it.

```bash
curl -X POST 'http://127.0.0.1:47831/v1/run/WORKFLOW_ID' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"profile": "P-0001"}'
```

The answer, shortened:

```json
{
  "status": "succeeded",
  "finished": true,
  "data": { "orders": [{ "number": "1048", "name": "Desk lamp, black", "total": "49.00" }] },
  "error": null
}
```

| You can also send | What it does |
| --- | --- |
| `"proxy": "http://user:password@203.0.113.5:8080"` | Uses this proxy for this one run. Each request can have another one |
| `"variables": { "limit": 100 }` | Values for the workflow |
| `"profiles": ["P-0001", "P-0002"]` | Runs it in several profiles |
| `"wait": 0` | Answers at once. Ask for the data later at `/v1/runs/RUN_ID` |

Several requests work at the same time if they use different profiles. Requests for the same profile run one after the other. A key can be limited to certain workflows and profiles. The copy that runs without installing uses port 47841. The full description for tools such as Postman is at `/v1/openapi.json`.

## Use it from anywhere

You can manage Tessera from any browser: on the same computer at `http://localhost:47833` (`47843` without installing), or from anywhere at an address of your own, such as `tessera.example.com`.

![Settings with the address on this computer and the own domain, both connected](images/own-domain.png)

1. Go to **Settings, Open in a browser** and choose **Connect a domain**.
2. Sign in to Cloudflare and choose your domain. A free account is enough.
3. Enter the address you want and choose a password.

You change nothing in your router. The API and AI agents can work over the same address, if you turn that on for them. The browsers open on the computer where Tessera runs, so that computer has to be on.

To move to another computer, **Export** the connection and **Import** it there. The same address then leads to the new computer.

## Users

Give other people a sign-in in **Settings, Users**. They use Tessera in a browser.

| Who | May |
| --- | --- |
| **Owner** | Everything |
| **Admin** | Everything but the domain, the web password, backups and updates |
| **User** | Only what you allow. Start with **Viewer**, **Operator** or **Editor**, then change single permissions |

You also choose which profiles a user sees. All others stay hidden.

## Backups

**Settings, Back up now** writes everything into one encrypted file: profiles with their files, workflows, scripts, agents and settings. It can also happen automatically every few days. A backup from Windows opens on a Mac, and the other way round. On another computer, sign in to your websites again, because the browser ties sign-ins to the computer.

Choose a password that you will find again. Nobody can open a backup without it.

## And also

- **Notifications**: the bell tells you about failed runs, broken proxies and waiting approvals.
- **Reports**: how many runs finished or failed, and what AI models used.
- **Activity**: what happened, and who did it. **Clear** deletes it.
- **Resources**: how much memory each browser uses.
- **Plugins**: messages to Slack, Discord or Microsoft Teams, proxies from the link of your provider, a check of texts on a page, and reports as JSON. You can write your own.
- **Light and dark**: as you like, or as your computer.
- **Updates**: Tessera tells you about a new version. An installed copy updates itself when you press **Update**, and your data stays.

## Your data

- Everything is stored on your computer. You need no Tessera account.
- Saved passwords and proxy logins are encrypted, with a key that only your account on the computer can use.
- Tessera asks GitHub for updates, and an address service (ipwho.is) for the location of your proxies. It connects to Cloudflare or an AI provider only if you set that up.
- Tessera checks the signature of every update before it installs it.

## What it does not do

- It does not solve or get past CAPTCHAs or other checks against bots.
- It does not make you invisible. Websites can still notice automation by what happens on the page.
- It works only while the computer is on and Tessera is running.

Use it with your own accounts and data, and follow the rules of the websites you visit.

## If something does not work

| What you see | What to do |
| --- | --- |
| A profile does not start because of its proxy | Look in **Settings, Proxies**. The reason is next to the proxy |
| "One more step: the browser" | The computer has no Google Chrome. Choose **Download** |
| An agent says that you opened the profile yourself | Close the profile. It opens again when it is needed |
| Your domain shows an error from Cloudflare | The computer is off, Tessera is not running, or the domain is turned off in Settings |
| "Too many wrong passwords" | Wait 15 minutes, or set a new password on the computer itself |
| Something else | **Settings, Activity** lists what happened |

---

Every option is explained one by one in the **[documentation](DOCUMENTATION.md)**.

This repository holds the finished program only. `latest.json` and `latest-mac.json` in each release are what Tessera reads to find updates.
