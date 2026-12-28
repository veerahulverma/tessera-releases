# Tessera documentation

This page explains every option of Tessera, one by one, in the order of the menu. For a short introduction and the download, see the [front page](README.md).

**How to read the tables.** "At first" is what is set until you change it. Most people can leave nearly everything as it is. The pictures show made-up example data.

## Contents

- **[The window](#the-window)**: [first start](#first-start), [menu](#menu), [keyboard](#keyboard), [notifications](#notifications-the-bell), [approval requests](#approval-requests)
- **[Profiles](#profiles)**: [the list](#the-list-of-profiles), [menu of a profile](#menu-of-a-profile), [several at once](#several-profiles-at-once), [export and import](#export-and-import-profiles)
- **[Settings of a profile](#settings-of-a-profile)**: [General](#1-general), [Connection](#2-connection), [Extensions](#3-extensions), [Device and region](#4-device-and-region), [Privacy](#5-privacy)
- **[Workflows](#workflows)**: [the list](#the-list-of-workflows), [the editor](#the-editor), [every step has](#what-every-step-has), [values](#values), [settings of a workflow](#settings-of-a-workflow)
- **[All workflow steps](#all-workflow-steps)**: [Flow](#steps-flow), [Browser](#steps-browser), [Data](#steps-data), [People](#steps-people), [Plugins](#steps-plugins)
- **[Scripts](#scripts)**: [the editor](#the-script-editor), [all functions](#all-script-functions)
- **[Run something](#run-something)**
- **[Schedules](#schedules)**
- **[Runs](#runs)**
- **[AI agents](#ai-agents)**: [set up](#set-up-a-chat-or-connect-an-agent), [permissions](#permissions-of-an-agent), [the chat](#the-chat)
- **[Reports](#reports)**
- **[Settings](#settings)**: [General](#settings-general), [Proxies](#settings-proxies), [Extensions](#settings-extensions), [Users](#settings-users), [API](#settings-api), [AI models](#settings-ai-models), [Plugins](#settings-plugins), [Resources](#settings-resources), [Activity](#settings-activity), [Updates and about](#settings-updates-and-about)
- **[API requests](#api-requests)**: [fields](#what-a-request-can-say), [answers](#answers), [addresses](#all-addresses)

---

## The window

### First start

If the computer has no Google Chrome, a bar at the top says **One more step: the browser**.

| Button | What it does |
| --- | --- |
| **Download** | Tessera downloads a browser of its own from Google. Nothing is installed on the computer |
| **Get Google Chrome instead** | Opens the page of Google Chrome. Tessera notices by itself when you have installed it |

On a Mac, Tessera asks once whether it should move to your Applications. **Move to Applications** is needed for updates and for starting by itself. **Only try it** runs it where it is.

### Menu

| Page | What is there |
| --- | --- |
| **Profiles** | Your separate browsers |
| **Workflows** | Jobs made of steps, without code |
| **Scripts** | Jobs written in code |
| **Schedules** | When workflows and scripts start by themselves |
| **Runs** | Everything that ran, with its log and result. A number shows how many are in progress |
| **AI agents** | Chats with an AI, and agents in other programs |
| **Reports** | Numbers about runs, AI use and proxies |
| **Settings** | Everything else |

Below the menu:

- **Stop all agents** pauses every AI agent and cancels what they are doing. You see it once you have an agent.
- **Sign out** is there only when you use Tessera in a browser.

The button at the top makes the menu narrow.

### Keyboard

On a Mac, press Command instead of Ctrl.

| Keys | What they do |
| --- | --- |
| Ctrl+K | Find a profile or an action, and start it from there, such as **Stop all browsers**, **Stop all agents** or **Stop all scripts** |
| Ctrl+N | New profile |
| Ctrl+F | Search profiles |
| Ctrl+1 to Ctrl+8 | Open a page of the menu |
| Ctrl+, | Open the settings |
| Ctrl+B | Make the menu narrow or wide |
| Ctrl+S | Save, while you write the code of a script |
| Ctrl+Z, Ctrl+Y | Undo and redo in the drawing of a workflow |
| Ctrl+D | Copy the selected step of a workflow |
| Delete | Delete the selected step or connection of a workflow |

### Notifications (the bell)

The bell at the top right lists failed runs, broken proxies, waiting approvals and new versions. Click one to go there.

| Button | What it does |
| --- | --- |
| **Mark all as read** | Removes the number on the bell |
| **Clear** | Empties the list |
| **Choose what to be told about** | Opens the [table of notifications](#notifications) in the settings |

### Approval requests

When an agent, a workflow or a script needs your yes, a card appears on every page. It says who asks, what it wants to do, in which profile and on which site.

| Button | What it does |
| --- | --- |
| **Approve** | It goes on |
| **Reject** | It does not do this |

If you do not answer in time, it counts as no. The time is 120 seconds at first, see [Wait for approval](#ai-agents-and-api).

---

## Profiles

A profile is a browser of its own, with its own cookies, sign-ins, history, downloads and connection.

### The list of profiles

| Option | What it does |
| --- | --- |
| **Search profiles** | Finds names, codes such as P-0001, tags, notes, proxies, addresses, places and devices |
| **Filter**, Status | **Any status**, **Running** or **Stopped** |
| **Filter**, Connection | **Any connection**, **Proxy**, **Proxy not working** or **Direct** |
| **Columns** | Chooses what the list shows: Proxy, Exit IP, Location, Script, Last opened, Created, Browser, Device, Notes. At first Exit IP, Location and Last opened |
| **Import** | Adds profiles from an export file |
| **New profile** | Creates one. See [Settings of a profile](#settings-of-a-profile) |
| **Launch** or **Stop** in a row | Opens or closes the browser |

Click the name of a column to sort by it, and again to turn the order around. Drag the edge of a column to change its width, and double-click the edge to reset it. The list shows 50 profiles on a page.

**Click a row** to see everything about the profile: status, connection, proxy, what happens if the proxy fails, exit IP, location, latency, the last problem, tags, extensions, environment, script, agents, notes and recent activity. **View all** opens the whole activity of this profile.

What the list says:

- **Status**: Running, Starting, Closing or Stopped.
- **Connection**: Direct, or the type of the proxy with *working*, *not working*, *checking* or *not checked*.
- **Exit IP** and **Location**: what websites see, from the last test.

### Menu of a profile

Press **…** at the end of a row, or click the row with the right mouse button.

| Option | What it does |
| --- | --- |
| **Launch**, **Stop** | Opens or closes the browser |
| **Launch for scripts and agents** | Opens it under the control of Tessera, so that AI agents can use it while you watch. Websites can see that such a browser is automated |
| **Check proxy** or **Check connection** | Tests the connection, and reads the address and location that websites see |
| **Run script…** | Runs a workflow or script in this profile |
| **Assign script…** | Chooses the workflow or script that belongs to this profile. It is then chosen first when you run something |
| **View runs** | What ran in this profile |
| **Edit** | Opens its settings |
| **Clone settings** | Makes a new profile with the same settings, without the sign-ins |
| **Export settings** | Saves its settings to a file |
| **Open downloads folder** | Opens the folder with its downloads, screenshots and saved tables |
| **View activity** | What happened with this profile |
| **Delete** | Deletes the profile with its sign-ins, history, bookmarks and downloads. This cannot be undone |

### Several profiles at once

Tick the boxes at the start of the rows. Hold Shift to tick all rows between two clicks. The buttons then appear below the list.

| Button | What it does |
| --- | --- |
| **Launch**, **Stop**, **Check connection** | For all chosen profiles |
| **Run script** | Runs one workflow or script in all of them |
| **Change**, **Connection…** | Changes how they connect, see below |
| **Change**, **Assigned script…** | Gives all of them the same workflow or script, or **No script** |
| **Export** | Saves the settings of all of them to one file |
| **Delete** | Deletes all of them |

**Change the connection of several profiles:**

| Option | What it does |
| --- | --- |
| **One proxy for all** | All of them use the proxy you choose |
| **A different unused proxy for each** | Each gets a working proxy that no other profile uses |
| **Direct** | All of them use the internet connection of this computer |
| **Strict proxy** | Blocks all traffic while the proxy is not working. On at first |

Open browsers move to another proxy at once. Changing between direct and proxy needs a restart of the browser.

### Export and import profiles

The file holds settings, notes and proxy addresses. Sign-ins, cookies, history and downloads are not in it. To move those too, use a [backup](#backup-and-recovery).

| Option | What it does | At first |
| --- | --- | --- |
| **Include proxy passwords** | Adds the passwords of the proxies, encrypted | Off |
| **Passphrase** | Protects those passwords. At least 8 characters. It is not saved, so keep it | Empty |
| **Export file** (import) | The file to read. You see which profiles are in it before anything is added | |

Importing never changes the profiles you already have.

---

## Settings of a profile

**New profile** and **Edit** show the same five steps. Only the name is needed. You can press **Create profile** as soon as you have entered one.

![The settings of a profile, with the five steps on the left](images/new-profile.png)

### 1. General

| Option | What it does | At first |
| --- | --- | --- |
| **Name** | How the profile is called. Up to 80 characters | Empty |
| **Tags** | Words to find and sort profiles. Separate them with commas. Up to 20 | Empty |
| **Start page** | Opens when the browser starts | Empty |
| **CDP mode** | Opens the browser with the connection of Chrome's developer tools. You rarely need this: the Tessera extension reads the same data, except the structure for screen readers. Websites can see that a browser with CDP mode is automated, also when you open it yourself | Off |
| **Color** | One of 8. The browser window has it too, so you can tell profiles apart | The next one |
| **Description** | A short text about the profile | Empty |
| **Notes** | Longer text. Agents do not see it | Empty |

### 2. Connection

| Option | What it does | At first |
| --- | --- | --- |
| **Direct** | Uses the internet connection of this computer | Chosen |
| **Proxy** | Sends all traffic through a proxy server | |

With **Proxy** you also have:

| Option | What it does | At first |
| --- | --- | --- |
| **Proxy** (list) | Your saved proxies that work. Search by name, address or country. **Add a new proxy** shows the fields below | |
| **Strict proxy** | On: the browser starts only if the proxy works, and all traffic is blocked while it does not. Off: the browser starts anyway, and pages fail to load until the proxy works | On |

**In both cases, Tessera never uses your own connection instead of the proxy.**

Fields of a new proxy:

| Option | What it does |
| --- | --- |
| **Paste a proxy** | Fills in all fields from one line: `IP:PORT`, `IP:PORT:USERNAME:PASSWORD` or `USERNAME:PASSWORD@IP:PORT` |
| **Type** | HTTP, HTTPS, SOCKS4 or SOCKS5 |
| **Host**, **Port** | The address of the proxy |
| **Username**, **Password** | The login of the proxy, if it has one. The password is encrypted before it is saved |
| **Test proxy** | Tests it now, and shows the address, the location and the speed |

### 3. Extensions

One switch for each extension. Turn on as many as you like.

| Option | What it does | At first |
| --- | --- | --- |
| **Tessera** | On: workflows and scripts run in your normal Chrome window, and websites see an ordinary browser. Off: they open a browser that Tessera controls, and websites can see that | On |
| Your own extensions | Everything you added in [Settings, Extensions](#settings-extensions) | Off |

- **Tessera** is not possible together with CDP mode, or with a device, a time zone or a test location in this profile. Tessera has to control the browser for those.
- An extension that can change the connection, such as a VPN, stays off in profiles with a proxy.
- With **Chrome for Testing**, the switch for Tessera is not shown, because that browser is always controlled.

### 4. Device and region

| Option | What it does | At first |
| --- | --- | --- |
| **Device** | Shows pages as a phone, tablet or another screen would, for testing. **Custom size** lets you enter your own | This computer |
| **Window size** | 1280 × 860, 1440 × 900, 1600 × 1000, 1920 × 1040 or 1024 × 768. Not used together with a device | 1280 × 860 |
| **User agent** | The text with which the browser introduces itself. For compatibility tests | The browser's own |
| **Language** | The language that websites are asked for, such as `en-US` | This computer's |
| **Time zone** | Such as `Europe/Berlin` | This computer's |
| **Location** | **Sites ask first**, **Blocked**, or **Test location** | Sites ask first |
| **Latitude**, **Longitude** | For **Test location**. Every site in this profile gets this place without asking | |

For **Custom size**:

| Option | What it does | At first |
| --- | --- | --- |
| **Page width**, **Page height** | The size of the page in pixels, from 240 to 7680 | 1280 × 800 |
| **Screen width**, **Screen height** | The size of the screen. It cannot be smaller than the page | 1280 × 800 |
| **Pixel ratio** | How sharp the screen is, from 0.5 to 5 | 1 |
| **Mobile layout** | Pages use their layout for phones | Off |
| **Touch input** | Pages can be touched instead of clicked | Off |

A device, a time zone and a test location work only while Tessera controls the browser, and websites can see that. Leave these three as they are for normal browsing.

### 5. Privacy

These replace the same settings inside the browser each time it starts.

| Option | What it does | At first |
| --- | --- | --- |
| **Block third-party cookies** | Other sites on a page cannot store cookies. Can break sign-in through another site | Off |
| **Secure connections only** | Warns before it opens a site without HTTPS | Off |
| **Send Do Not Track** | Asks sites not to follow you. Sites may ignore it | Off |
| **Restrict WebRTC** | Keeps video calls from showing your network addresses. Some calls may fail | Off. Always on with a proxy |
| **Camera** | **Sites ask first** or **Blocked** | Sites ask first |
| **Microphone** | **Sites ask first** or **Blocked** | Sites ask first |
| **Notifications** | **Sites ask first** or **Blocked** | Sites ask first |

---

## Workflows

A workflow does a job in the browser, step by step. You draw it, or an [AI agent](#ai-agents) builds it for you.

### The list of workflows

| Option | What it does |
| --- | --- |
| **New workflow** | Opens the editor with a first example: **Start**, then **Go to address** |
| **Import** | Opens a workflow from a file. Nothing is saved until you press **Save** |
| **Run** | [Runs it](#run-something) |

In the menu **…** of a workflow:

| Option | What it does |
| --- | --- |
| **Edit** | Opens the drawing. A click on the name does the same. If you may not change workflows, it says **Look at it** |
| **View runs** | Its past runs |
| **Duplicate** | Makes a copy |
| **Export** | Saves it to a file. Secret values are not included |
| **Use with the API…** | Shows its ID and an example that is [ready to copy](#show-an-example) |
| **Delete** | Deletes it with its earlier versions and schedules. Logs of past runs stay |

### The editor

![The editor: the steps to choose from on the left, the drawing in the middle, the settings of a step on the right, the log and the result below](images/workflow.png)

| Where | What you do there |
| --- | --- |
| Left | **Search steps**, and click a step to add it below the selected one, or drag it to a place |
| Middle | The drawing. Drag from the dot under a step to the next step to connect them. Click a line and press Delete to remove it |
| Right | The settings of the selected step, or a list of what is still to finish |
| Below | The last runs of this workflow, with log and result |

| Button | What it does |
| --- | --- |
| **Undo**, **Redo** | Take back a change, or bring it back |
| **Tidy up** | Arranges the steps in rows |
| **+**, **−** and the frame | Zoom in, zoom out, show everything |
| **Discard** | Goes back to the last saved version |
| **More (…)**, **Settings** | [Settings of the workflow](#settings-of-a-workflow) |
| **More (…)**, **Earlier versions** | Every save with a change is kept, up to 50. **Load** brings one back into the editor. Save to keep it |
| **Save** | Saves it |
| **Run** or **Save and run** | Runs it |

A step that is not connected to Start does not run.

### What every step has

| Option | What it does | At first |
| --- | --- | --- |
| **Pick** | Next to an element field. Choose a profile, press **Pick**, and click the element in the browser. Escape cancels | |
| **Insert a value** | Puts something that an earlier step found, or one of your own values, where the cursor is | |
| **Allow** | Appears if the step needs a permission that the workflow does not have yet | |
| **Delete step** | Removes it. The steps around it stay connected | |

Under **More options**:

| Option | What it does | At first |
| --- | --- | --- |
| **Name of the step** | Your own name for it, also shown in logs | The type of the step |
| **Save as** | The name for what the step finds. Letters, numbers and `_` | A name such as `cookies` |
| **Wait at most (seconds)** | How long it waits for the element | 30 |
| **If it fails** | **Stop the workflow**, or **Go on with the next step**, for example for a banner that is not always there | Stop the workflow |

**An element** can be written in three ways: a CSS selector such as `.price`, a text such as `text=Sign in`, or a role such as `role=button[name="Sign in"]`. With **Pick** you do not need to know them.

### Values

What a step finds has a name. Write `{{name}}` in a field of a later step to use it.

| Write | You get |
| --- | --- |
| `{{orders}}` | What the step with the name `orders` found |
| `{{orders.total}}` | One part of it |
| `{{item}}`, `{{item.price}}` | Inside a loop: the current entry, or a part of it |
| `{{index}}` | Inside a loop: its number, from 1 |
| `{{profile.name}}` | The name of the profile |
| `{{limit}}` | A value of your own with the name `limit` |

When the run is finished, you get everything the steps found, each under its name.

### Settings of a workflow

Open the menu **…** at the top of the editor and choose **Settings**.

**Description** is a short text that the list shows.

**Permissions.** Each one is **Allow**, **Ask me** or **Block**. With **Ask me**, the run stops before each such step until you answer.

| Permission | What it covers | At first |
| --- | --- | --- |
| **Click, type and submit** | Can buy, post or change accounts | Allow |
| **Run JavaScript in pages** | Full control of the page | Block |
| **Use files** | Upload, download, read and write in the folder of the profile | Block |
| **Read network, console, cookies and storage** | Can include sign-ins | Block |
| **Send API requests and use plugins** | Without the browser, through the same connection | Block |

If a workflow made by an agent works only on certain sites, **Allow all sites** removes that limit.

**Your own values.** Values that can be different for each run. **Add** makes a new one.

| Option | What it does | At first |
| --- | --- | --- |
| Name | Used as `{{name}}`. Letters, numbers and `_`, starting with a letter | Empty |
| Type | **Text**, **Number**, **Yes or no**, or **Secret**. Use Secret for passwords: it is stored encrypted, and hidden in logs and results | Text |
| Value | Used if a run gives no other | Empty |
| Description | Shown when someone runs the workflow | Empty |
| **Required** | It cannot run without this value | Off |

**How it runs:**

| Option | What it does | At first |
| --- | --- | --- |
| **Browser window** | **Visible**: you can watch it. **Headless, without a window**: it works in the background. Some websites treat a browser without a window differently, and can see that it is automated | Visible |
| **Time limit (minutes)** | The run stops after this time. 1 to 1440 | 30 |
| **Extra attempts** | How often it starts again after a technical failure, such as a lost connection. Each attempt starts from the beginning. 0 to 10 | 0 |
| **Wait between attempts (seconds)** | Shown if there are extra attempts. 0 to 3600 | 30 |
| **Start again after an interruption** | If Tessera closes during a run. Leave it off if doing a step twice would be a problem | Off |
| **Leave the browser open** | Otherwise a browser that was opened for the run is closed at the end | Off |

---

## All workflow steps

### Steps: Flow

#### Start

Where the workflow begins. Every workflow has exactly one.

#### Condition

Goes one way or the other. It has two ways out: **Yes** and **No**.

- **Check**: what it looks at.
  - **An element is on the page**: enter the **Element**. **Wait for it at most (seconds)** gives it time to appear, 0 at first.
  - **The page shows a text**: enter the **Text**.
  - **The address**: compare it in one of [six ways](#compare-an-address).
  - **A value**: enter the **Value**, choose how it **Is** (equal to, different from, containing, greater than, less than, empty, not empty), and enter what it is **Compared with**.

#### Loop

Repeats steps. Connect the steps to repeat to **Each**, and what comes afterwards to **Done**.

- **Repeat**: **For each item of a list**, or **A number of times**.
- **List**: the list to go through, such as `{{orders}}`. Inside, use `{{item}}` and `{{index}}`.
- **Times**: how often. 3 at first.

#### End

Ends the workflow early, for example on one side of a condition. You do not need it otherwise.

- **Return only**: gives back only this, such as `{{orders}}`. Leave it empty to get everything.

### Steps: Browser

#### Open browser

Opens the browser of the profile, or a new tab if it is open already. No fields. A workflow that begins with another step opens the browser by itself.

#### Go to address

Opens a page and waits until it has loaded.

- **Address**: such as `https://example.com`. If it has values in it, you see the full address below the field.

#### Click

Clicks an element. Waits for it to appear.

- **Element**: what to click.

#### Type

Replaces the text in a field.

- **Element**: the field.
- **Text**: what to write. Empty clears the field.
- **Press Enter afterwards**: off at first.

#### Choose option

Chooses from a dropdown.

- **Element**: the dropdown.
- **Option**: the text or value of the entry.

#### Point at

Moves the mouse over an element, for example to open a menu.

- **Element**: where to point.

#### Upload file

Puts files into a field of the page.

- **Element**: the field for files itself, often `input[type=file]`.
- **File name**: a file in the downloads folder of the profile. For several files, write one name on each line. **Open downloads folder** in the menu of the profile shows the folder.

#### Answer pop-ups

Answers messages of a page that have the buttons OK and Cancel. Put it before the step that makes the message appear. It counts until the next step of this kind.

- **Answer**: **OK** or **Cancel**.
- **Text to enter**: for messages that ask for a text.

#### Wait

Waits for a time or for something on the page.

- **Wait for**:
  - **A time**: the number of **Seconds**, 5 at first.
  - **An element**: until this **Element** appears.
  - **A text**: until **The text** *is part of the page*, *is exactly an element's text*, or *is no longer there*. Enter it under **Text**.
  - **An address**: until **The address** fits in one of [six ways](#compare-an-address). Enter it under **Text**.
- **Seconds**: for the last three, the longest time to wait.

#### Switch tab

Continues in another tab of this run.

- **Tab**: **The newest** or **The first**.

#### Close browser

Closes the browser. A later step can open it again. No fields.

#### Compare an address

**Condition**, **Wait**, **Response data** and **Network log** compare addresses in the same six ways:

| Way | Fits when the address |
| --- | --- |
| **contains** | has this text somewhere. This is set at first |
| **is exactly** | is this one. You can leave out `https://` |
| **starts with** | begins with this. You can leave out `https://` |
| **ends with** | ends with this |
| **does not contain** | does not have this text |
| **fits a pattern with \*** | fits, where `*` stands for any text, such as `shop.example.com/orders/*` |

### Steps: Data

The steps from **Network log** to **Page details** need the Tessera extension, which every new profile has, or CDP mode.

#### Read data

Takes something from the page.

- **Read**:
  - **The text of an element**
  - **An attribute of an element**: also enter the **Attribute**, such as `href`.
  - **A list of items**: the **Element** is the one that repeats. Under **Fields**, enter a name and where it is inside the item, such as `.price` or `a@href`. You get a table with one row for each item.
  - **The page title**
  - **The address**

#### Screenshot

Saves a picture in the folder of the profile.

- **The whole page**: also what is below the visible part. Off at first.
- **File name** (more options): made by itself if empty.

#### API request

Sends a request without the browser, through the connection of the profile.

- **Address**: where to send it.
- **Method**: GET, POST, PUT, PATCH or DELETE. GET at first.
- **Body**: what to send, for all methods but GET.
- **Headers** (more options): pairs of name and value.
- **Fail if the answer is an error** (more options): on at first.

Later steps use `{{answer.body}}` and `{{answer.status}}`, if the step is saved as `answer`.

#### Response data

Takes what the website sent to the page, such as the JSON behind a list. Put it after the step that loads it. Each response is used once.

- **Address or part of it**: such as `/api/orders`.
- **The address** (more options): one of [six ways](#compare-an-address).
- **Method** (more options): **Any** at first.
- **Take** (more options): **The data of the newest** at first, **The newest, with status and headers**, or **All so far, as a list**.

#### Network log

Takes every request of the tab with status, headers, sent data and time.

- **Address or part of it**: leave it empty for all.
- **Only if the address** (more options): one of [six ways](#compare-an-address).
- **Include the content of responses**: off at first.

#### Console

Takes the messages and errors that the page wrote to its console. No fields.

#### WebSocket

Takes the live messages that the page sent and received. No fields.

#### Cookies

Takes every cookie of the open site, with name, value, domain, path, expiry, HttpOnly, Secure and SameSite. HttpOnly cookies are included. No fields. If a site sets a cookie only after a moment, put a **Wait** before this step.

#### Site storage

Takes what the open site keeps in the browser.

- **Read**: **Local storage** or **Session storage**.

#### Page details

Takes what the browser knows about the page.

- **Read**: **The full HTML**, **Performance figures**, or **The structure for screen readers (only CDP mode)**.

#### JavaScript

Runs your own code in the page.

- **Code**: write `return` before what you want to keep. `{{orders}}` stands for the value itself, so write it without quotes. The step tells you at once if the code has a mistake. To use the result in later steps, give it a name under **Save as**.

#### Download file

Clicks an element that starts a download, and waits until the file is complete. The file is in the downloads folder of the profile, and later steps use its name as `{{file}}`.

- **Element**: what to click. It waits 120 seconds at first.

#### Save table

Writes a list to a CSV file that spreadsheets can open.

- **List**: such as `{{orders}}`.
- **File name**: `data.csv` at first.

### Steps: People

#### Human approval

Stops until someone answers. It has two ways out: **Yes** and **No**. No answer counts as no.

- **Question**: what you want to be asked.

### Steps: Plugins

[Plugins](#settings-plugins) can add steps of their own. Two come with Tessera:

- **Check wording**, from *Page wording*: looks for texts on the page. **Must be on the page** and **Must not be on the page** take one text per line. **Fail if something is wrong** is on at first.
- **Send message**, from *Webhook messages*: sends the text in **Message** to Slack, Discord, Microsoft Teams or your own server.

---

## Scripts

A script does the same as a workflow, written in JavaScript or TypeScript. The list has the same options as the [list of workflows](#the-list-of-workflows), with **New script** in the place of **New workflow**. **Import** also reads plain `.js` and `.ts` files.

### The script editor

| Where | What it does |
| --- | --- |
| **Setup** | Description, permissions, variables and options. They are the same as the [settings of a workflow](#settings-of-a-workflow). **Variables** are your own values, and the code reads them as `vars.name` |
| **Reference** | All functions. Click a name to put it into the code |
| **Versions** | Every save with a change is kept, up to 50. **Load** brings one back into the editor |
| **Discard** | Goes back to the last saved version |
| **Save**, **Run** or **Save and run** | Saves it, and runs it |
| **Go to line …** | After an error: shows the line where it happened |

What the script gives back with `return` is the result of the run.

### All script functions

<details>
<summary><b>Show all functions</b></summary>

All of them but `log` and `vars` are used with `await`. Actions wait for the element. All take a last argument with `timeout` in milliseconds.

**The page**

| Function | What it does |
| --- | --- |
| `page.goto(url)` | Opens an address and waits for it to load |
| `page.back()`, `page.forward()`, `page.reload()` | Goes back, forward, or loads again |
| `page.url()`, `page.title()` | The address and the title |
| `page.click(selector, { button, double })` | Clicks an element |
| `page.hover(selector)` | Moves the pointer over an element |
| `page.fill(selector, text)` | Replaces the text in a field. The text is not logged |
| `page.press(key)` | Presses a key, such as `Enter` or `Control+A` |
| `page.select(selector, value)` | Chooses from a dropdown |
| `page.check(selector, on)` | Ticks or clears a checkbox |
| `page.scroll(target)` | Scrolls by pixels, to an element, or to `'top'` or `'bottom'` |
| `page.waitFor(selector, { state })` | Waits for an element to appear or disappear |
| `page.waitForText(text, { match })` | Waits for a text, or until it is gone |
| `page.waitForUrl(part, { match })` | Waits until the address fits |
| `page.matchesUrl(part, match)` | Whether the address fits now |
| `page.waitForLoad(state)` | Waits until the page has loaded |
| `page.exists(selector)`, `page.count(selector)` | Whether an element is there, and how many |
| `page.text(selector)`, `page.texts(selector)` | The text of one element, or of all that match |
| `page.attribute(selector, name)`, `page.value(selector)` | An attribute, or the value of a field |
| `page.extract(selector, { name: 'h2', link: 'a@href' })` | A table: one object for each match |
| `page.evaluate(code)` | Runs JavaScript inside the page |
| `page.screenshot(name, { fullPage })` | Saves a picture in the folder of the profile |
| `page.upload(selector, name)` | Puts a file from that folder into the page |
| `page.download(selector)` | Clicks, waits for the download, and gives the file name |
| `page.dialogs(answer, text)` | How to answer messages of the page |
| `page.activate()`, `page.close()` | Shows the tab, or closes it |

**What the browser loads and stores**

| Function | What it does |
| --- | --- |
| `page.response(address, { match, method, take })` | What the website sent to the page |
| `page.requests({ address, match, bodies })` | Every request of the tab |
| `page.consoleMessages()` | Messages and errors in the console |
| `page.socketMessages()` | WebSocket messages |
| `page.cookies()` | Every cookie of the open site, HttpOnly too |
| `page.storage('local')` | Local storage, or with `'session'` session storage |
| `page.details('html')` | The full HTML, or with `'performance'` performance figures. `'accessibility'` needs CDP mode |

**Tabs, files and requests**

| Function | What it does |
| --- | --- |
| `tabs.open(url)`, `tabs.list()` | Opens a tab, or lists the tabs of this run |
| `tabs.waitForNew(action)` | Does something, and gives you the tab that it opens |
| `files.list()`, `files.read(name)` | Files in the folder of the profile |
| `files.write(name, text)`, `files.writeCsv(name, rows)` | Saves a text file, or a table |
| `request(url, { method, headers, body })` | Sends a request without the browser |
| `plugins.run(plugin, action, values)` | Runs an action of a plugin |

**The run**

| Function | What it does |
| --- | --- |
| `vars.name` | A variable of this run |
| `profile` | The profile: `id`, `code`, `name`, `tags` |
| `log(…)`, `log.warn(…)`, `log.error(…)` | Writes a line to the log |
| `sleep(milliseconds)` | Waits |
| `approve(question)` | Asks you. False if you reject it or do not answer in time |

</details>

---

## Run something

**Run** asks only for what is not known yet.

| Option | What it does |
| --- | --- |
| **Script** | Which workflow or script. Asked if you started from a profile |
| **Profiles** | In which profiles it runs. Profiles to which it is assigned are ticked already. In a long list you can search, or choose **Select all** |
| Your own values | One field for each. Empty uses the value saved in the workflow |
| **Turn it on** | Appears if a profile does not use the Tessera extension, because websites would then see an automated browser |

Closed browsers are opened for the run and closed again afterwards. One profile never has two runs at once: the others wait.

While something runs:

| Button | What it does |
| --- | --- |
| **Pause**, **Resume** | Stops before the next step, and goes on |
| **Stop** | Ends the run |

---

## Schedules

A schedule starts a workflow or script by itself. Tessera has to be running for this.

| Option | What it does | At first |
| --- | --- | --- |
| **Name** | How the schedule is called | Empty |
| **Script** | The workflow or script to run | |
| **Profiles** | In which profiles | Those it is assigned to |
| **Repeat** | **Once**, **Every day**, **Every week**, **Every month** or **Cron expression** | Every day |
| **Time** | When, in the time zone of this computer | 09:00 |
| **Date and time** | For **Once** | In one hour |
| Days | For **Every week** | Monday to Friday |
| **Day of the month** | For **Every month**: 1 to 28, or **Last day** | 1 |
| **Expression** | For **Cron expression**: minute, hour, day, month, weekday | `0 9 * * 1-5` |
| Your own values | Used for these runs. Empty uses the saved ones | Empty |
| **Catch up after a missed time** | Runs once when Tessera opens or the computer wakes up, if the time has passed | Off |

Below **Repeat** you see the next times. In the list, the switch turns a schedule on and off. **Edit** changes it, and the menu **…** has **Run now**, **View runs** and **Delete**.

---

## Runs

Everything that ran, the newest first.

| Option | What it does |
| --- | --- |
| **All scripts** | Shows only the runs of one workflow or script |
| **All runs** | Shows only runs that are **In progress**, **Finished**, **Failed** or **Stopped** |
| **Stop all** | Stops everything that runs or waits |
| **Clear** | [Deletes the logs](#clear-the-logs) |
| **Pause**, **Resume**, **Stop** | For a run in progress |
| **Run again** | Repeats it with the same profile and values |
| **Load older** | Shows earlier runs |

Click a run to see its details:

| Option | What it does |
| --- | --- |
| **Open workflow** or **Open script** | Opens what ran |
| **Open files** | The folder with the files that it saved |
| **Result** | The data. **Copy** puts it on the clipboard |
| **Log** | What it did, line by line |

| Status | Meaning |
| --- | --- |
| Waiting | It starts when its profile is free, or when fewer others run |
| Running, Paused | It is in progress |
| Finished | It has done everything |
| Failed | A step did not work. The run names the step and the reason |
| Stopped | Someone stopped it |
| Cut short | Tessera closed during the run |

### Clear the logs

**Clear** is in **Runs** and in **Settings, Activity**. Only the owner and admins see it.

| Option | What it deletes | At first |
| --- | --- | --- |
| **Runs** | Runs with their logs and results, also in reports. Files that they saved, and runs in progress, stay | On |
| **Activity** | Everything noted about browsers, proxies and people | On |
| **Log file** | Technical messages of Tessera | On |

This cannot be undone. Backups that you made yourself keep what is in them.

---

## AI agents

An AI does a job in the browser and saves it as a workflow. There are two ways:

| Option | What it is |
| --- | --- |
| **Chat with an AI here** | You talk to the AI in Tessera. For online models you need a key from your own account there |
| **Use the agent you already have** | A program such as Claude Code or Cursor connects to Tessera. You talk to it there |

Later, both are under **Connect**.

### Set up a chat, or connect an agent

| Option | What it does | At first |
| --- | --- | --- |
| **Name** | How the agent is called | Assistant, or Claude Code |
| **Model** (chat) | Which model thinks for it. **Connect an AI provider** [adds one](#settings-ai-models) | |
| **Effort** (chat) | How long it thinks: **Low**, **Medium** or **High**. Only for models that accept it | Medium |
| **Profiles it may use** | It cannot see any others | None |
| **Works from anywhere** (other program) | It can also connect over your domain, from any computer | Off |

Under **More options**:

| Option | What it does | At first |
| --- | --- | --- |
| **Instructions** (chat) | What it should always know, such as the addresses of your sites | Empty |
| **Permissions** | See the next table | |
| **Sites it may open** | One per line. `*` is every site, `*.example.com` includes everything in front of it | `*` |
| **Workflows and scripts it may use** | It may also use those it creates itself | None |
| **Calls per minute** | How much it may do in a minute. 1 to 6000 | 120 |
| **Permissions expire** or **Token expires** | **Never**, or in 1, 7, 30 or 90 days | Never |
| **Steps** (chat) | Limit for one task. 1 to 500 | 60 |
| **Minutes** (chat) | Limit for one task. 1 to 1440 | 30 |
| **Tokens** (chat) | Limit for one task, read and written together | 2,000,000 |

### Permissions of an agent

Each one is **Allow**, **Ask me** or **Block**. With **Ask me**, an [approval request](#approval-requests) appears.

| Permission | What it covers | At first |
| --- | --- | --- |
| **See assigned profiles** | Name, status and number of tabs | Allow |
| **Launch and close browsers** | Only those of its profiles | Allow |
| **Create profiles** | New profiles then belong to the agent | Block |
| **Read pages** | Text, structure, screenshots and console errors | Allow |
| **Open addresses and tabs** | Only allowed sites | Allow |
| **Click, type and submit** | Can buy, post or change accounts | Ask me |
| **Run JavaScript in pages** | Full control of the page | Block |
| **Upload files** | Only from the folder of the profile | Block |
| **Save files** | Reports and tables, in the folder of the profile | Allow |
| **Create and change workflows** | Each earlier version is kept | Allow |
| **See workflows and scripts** | Those you chose, and runs it started | Allow |
| **Run workflows and scripts** | Those you chose, with their own permissions | Ask me |
| **Read activity** | Only its own | Allow |

### The setup for another program

When you connect an agent, Tessera shows what to paste there. The token in it is shown only once.

| Option | What it is |
| --- | --- |
| **Claude Code** | One command for the terminal |
| **MCP over HTTP** | Text for the settings file of programs that use MCP |
| **REST** | For your own program |
| **Copy setup** | Puts the setup on the clipboard |
| **Token only**, **Copy token** | Only the token, for programs that ask for it in a field of their own |
| **Get a new setup** | A new token, if you lost it. The old one stops working |
| **Let agents connect** | Appears if other programs are not allowed to connect at the moment, and [allows it](#ai-agents-and-api) |

### Menu of an agent

| Option | What it does |
| --- | --- |
| **Edit…** | Changes everything above |
| **Pause**, **Resume** | It can do nothing until you resume it |
| **View activity** | What it did |
| **Remove…** | Deletes it. The workflows it created stay |

### The chat

| Option | What it does |
| --- | --- |
| **New chat** | Starts a new conversation |
| **Assistant** | Which AI answers, if you have several |
| Message | Describe the job and name the site. Enter sends it, Shift+Enter makes a new line. You can add something while it works |
| **Pause**, **Resume** | Stops before the next step, so that you can use the browser yourself |
| **Stop** | Ends the task |
| **Continue** | Goes on after it ended early |
| **Plan** | What the AI wants to do, and what is done |
| A step | Click it to see what it did, with its picture |
| **Open workflow** | Opens the workflow that it saved |
| **Rename…**, **Delete** | In the menu **…** of a chat |

At the top you see how many tokens the chat used, and what it cost if you entered [prices](#models-and-prices).

---

## Reports

| Option | What it does | At first |
| --- | --- | --- |
| Period | **Last 7 days**, **Last 30 days**, **Last 90 days** or **Last 12 months** | Last 30 days |
| **Export** | Saves a table as a CSV file: **Script and workflow runs**, **Assistant tasks and costs**, **Proxies, without logins**, or **Activity** | |

The page shows:

- **Runs that finished**, and how long the **Average run** took.
- **Assistant tasks** and **AI cost**.
- **Proxies working now**.
- **Script and workflow runs** and **AI tokens** over time.
- **Most used scripts**, **AI models** and **Agents**.

---

## Settings

Changes are saved at once. A field with a number is saved when you press Enter or leave it.

### Settings: General

#### Appearance

| Option | What it does | At first |
| --- | --- | --- |
| **Theme** | **Match Windows** (or macOS), **Light** or **Dark** | Match the computer |

#### Open in a browser

Lets you use Tessera in any browser, on this computer or from anywhere.

| Option | What it does | At first |
| --- | --- | --- |
| **On this computer** | Opens Tessera at `http://localhost:47833`. Only this computer can reach it, and it asks for the web password | Off |
| **Port** | Changes the number at the end of that address. 1024 to 65535 | 47833, or 47843 in the copy that runs without installing |
| **Copy**, **Open** | Copies the address, or opens it | |
| **Use Tessera from your own domain** | **Connect a domain** sets up an address such as `tessera.example.com`. **Import** reads a connection from another computer | Not connected |
| The switch next to the domain | Turns access from outside on and off | On after you connect |
| **Web password** | **Change** sets a new one. **Sign everyone out** ends every sign-in, also those of [users](#settings-users) | |
| **Move to another computer** | **Export** saves the address, its tunnel and the web password in one encrypted file. **Import** reads it on the other computer | |
| **Another domain or address** | **Change** connects another one. **Remove** makes Tessera forget it. Delete the tunnel and the DNS record at Cloudflare yourself | |

**Connect a domain** asks for:

| Option | What it is |
| --- | --- |
| **Continue to Cloudflare** | Opens Cloudflare. Sign in, choose the domain and select **Authorize**. The DNS of the domain has to be at Cloudflare. A free account is enough |
| **Address** | Any name in front of your domain |
| **Web password**, **Password again** | At least 12 characters. Use one that you use nowhere else |
| **Replace what is there** | Appears if something already answers at this address |
| **I have a tunnel token** | Only if you made a tunnel at Cloudflare yourself. It asks for the **Address**, the **Port** (47832) and the **Token** |

Turn the address off on the old computer before you import it on a new one. While both are on, visitors reach either one.

#### Browsers

| Option | What it does | At first |
| --- | --- | --- |
| **Profiles open in** | **Google Chrome** is the normal browser of the computer. **Chrome for Testing** is a version that Google makes for tests: it is always controlled by Tessera, and websites can see that. Each of the two keeps its own sign-ins | Google Chrome |
| **Browsers open at once** | Each one uses its own memory. 1 to 200 | 10 |
| **Open a browser again after a crash** | With the pages it showed, at most twice in ten minutes | On |

#### Working in the background

| Option | What it does | At first |
| --- | --- | --- |
| **Keep running when the window is closed** | Schedules, scripts and agents go on. An icon stays next to the clock, or in the menu bar of a Mac. Its menu has **Open Tessera**, **Close all browsers** and **Quit** | Off |
| **Start with Windows**, or **Start with your Mac** | Opens Tessera by itself after you sign in to the computer. Only in an installed copy | On |

#### Backup and recovery

| Option | What it does | At first |
| --- | --- | --- |
| **Back up everything** | **Back up now** writes profiles with their sign-ins and files, scripts, agents and settings into one encrypted file | |
| **Automatic backups** | **Set up** makes one every few days while Tessera runs. **Turn off** stops that | Off |
| **Restore** | **Restore a backup** shows what is in the file, then replaces everything in Tessera with it | |
| **Data from before a restore** | Appears after a restore. **Go back to it** brings it back, **Delete** frees the space | |

When you back up:

| Option | What it does | At first |
| --- | --- | --- |
| **Password** | At least 8 characters. **Without it nobody can open the backup, and it cannot be recovered** | Empty |
| **Close open browsers first** | The sign-ins of open browsers cannot be read, so they would be missing | On |

For automatic backups:

| Option | What it does | At first |
| --- | --- | --- |
| **Folder** | Where they are saved. A drive outside of the computer is best | Not chosen |
| **Every (days)** | 1 to 30 | 1 |
| **Keep the last** | How many are kept. 1 to 50 | 7 |

Sign-ins to websites come back only on the account of the computer where the backup was made. Everything else comes back on any computer.

#### Scripts and workflows

| Option | What it does | At first |
| --- | --- | --- |
| **Runs at the same time** | The others wait their turn. 1 to 50 | 3 |

#### AI agents and API

| Option | What it does | At first |
| --- | --- | --- |
| **Chats at work at the same time** | Each agent does its own tasks one after the other. 1 to 20 | 3 |
| **Let other programs connect** | For AI agents in other programs, and for the API | On |
| **Port** | The number in the address for them. 1024 to 65535 | 47831, or 47841 in the copy that runs without installing |
| **Wait for approval** | How many seconds an [approval request](#approval-requests) waits. After that it is rejected. 10 to 3600 | 120 |

#### Monitoring

| Option | What it does | At first |
| --- | --- | --- |
| **IP service** | Which service tells the address and location during a test | `https://ipwho.is/` |
| **Check running proxies every** | How many seconds between two tests of the proxies of open browsers. 0 turns it off. At most 3600 | 120 |

#### Notifications

For each event, choose where you are told about it: in the bell of Tessera, as a message of Windows or macOS, or through a [plugin](#settings-plugins), such as Slack.

| Tell me when | In Tessera | Windows or macOS | Plugins |
| --- | --- | --- | --- |
| **An approval is waiting** | | On | On |
| **A script or workflow failed** | On | On | On |
| **A script or workflow finished** | | | |
| **A schedule was missed** | On | | |
| **An assistant could not finish** | On | On | On |
| **An assistant finished** | On | On | |
| **A proxy in use stopped working** | On | On | On |
| **A browser closed unexpectedly** | On | On | On |
| **A browser keeps using more memory** | On | On | |
| **An automatic backup failed** | On | On | On |
| **Damaged data was replaced** | On | On | On |
| **Someone signed in on your domain** | On | On | |
| **A new version is available** | On | On | |
| **A plugin failed** | On | | |

The table shows what is on at first. Windows and macOS show a message only while you use another window.

### Settings: Proxies

![Proxies that work, and below them those that do not, with the reason](images/proxies.png)

| Option | What it does | At first |
| --- | --- | --- |
| **Add proxies** | Paste them here, one per line: `IP:PORT`, `IP:PORT:USERNAME:PASSWORD` or `USERNAME:PASSWORD@IP:PORT`. Start a line with a type, such as `socks5://`, to set it for that line. New proxies are tested at once | |
| **Type for lines without one** | HTTP, HTTPS, SOCKS4 or SOCKS5 | HTTP |
| **Or read a file** | Takes the lines from a text file | |
| **Check automatically** | **Off**, or every 5, 10, 15 or 30 minutes, hour, 6 hours or 24 hours. Each check also tests the proxies that do not work | Every 30 minutes |
| **Test all** | Tests every proxy now | |
| **Search proxies** | Finds names, addresses, types, usernames and places | |
| **Columns** | Type, Exit IP, Location, Latency, Used by, Last test, Username, Added | All but Username and Added |

- **Working** lists the proxies that work, and those that are not tested yet.
- **Not working** lists the others with the reason. Profiles cannot choose these. One that works again moves back up by itself.

In each row: **Test** tests it now. The menu **…** has **Edit** and **Remove**. Tick several to test or remove them together. A proxy that a profile still uses is not removed.

**Edit** shows the same fields as a [new proxy](#2-connection), an optional **Name**, and the **Recent tests**. Open browsers follow a change at once.

### Settings: Extensions

Add an extension once. Then turn it on in the profiles that should have it.

| Option | What it does |
| --- | --- |
| **Address in the Chrome Web Store** | Paste the address of the extension and press **Add** |
| **Choose a file** | A `.zip` or `.crx` file |
| **Choose a folder** | The folder of an extension |
| **Turn on**, or **On in … profiles** | Chooses the profiles that have it |
| **Look for a new version** | In the menu **…**, for extensions from the store. New versions do not come by themselves |
| **Choose a newer file** | In the menu **…**, for extensions from a file |
| **Remove** | Turns it off everywhere and deletes its files |

Before anything is added, you see the version and what the extension can do. Add only extensions that you trust. An open browser has a new extension after a restart.

### Settings: Users

Gives other people a sign-in of their own. They use Tessera in a browser, at your address.

| Option | What it does | At first |
| --- | --- | --- |
| **Add user** | Creates a sign-in | |
| **Name** | For signing in. An email address works too | Empty |
| **Password** | At least 12 characters. **New one** makes another one, **Copy** copies it. Give it to the person yourself | Made for you |
| **Role** | **User** does only what you allow. **Admin** does everything, and adds users. Only the owner can add admins | User |
| **Start with** | **Viewer**, **Operator** or **Editor** fills in the permissions below | Operator |
| **Permissions** | One level for each area, see below | |
| **Profiles** | **All profiles**, or **Only chosen ones**. Everything else stays hidden from this person | All profiles |

What each area can be set to, and what the three starting points mean:

| Area | Levels | Viewer | Operator | Editor |
| --- | --- | --- | --- | --- |
| **Profiles** | No access, See, Open and close, Change settings, Create and delete | See | Open and close | Create and delete |
| **Proxies** | No access, See, Add and change | No access | No access | Add and change |
| **Workflows, scripts and runs** | No access, See, Run, Create and change | See | Run | Create and change |
| **Schedules** | No access, See, Create and change | See | See | Create and change |
| **AI chats** | No access, Chat | No access | No access | Chat |
| **Approval requests** | No access, Approve and reject | No access | Approve and reject | Approve and reject |
| **Reports** | No access, See and export. Needs all profiles | No access | No access | See and export |
| **Activity** | No access, See | See | See | See |

Someone who may change workflows can also use the secret values saved in them.

In the menu **…** of a user:

| Option | What it does |
| --- | --- |
| **New password…** | The old one stops working, and the person is signed out |
| **Sign out everywhere** | Ends all sign-ins of this person |
| **Suspend** | The person cannot sign in, and keeps the permissions for later |
| **Allow to sign in again** | Takes that back |
| **Delete…** | Removes the person. The profiles and workflows they made stay |

**The owner** is you: at the computer, or in a browser with the name `admin` and the web password. Changing the domain, the web password and backups is possible only at the computer itself.

**Your account** is what a user sees in the place of the settings: under **What you may do** their permissions, and **Change password**.

### Settings: API

Lets your other programs run workflows and scripts, and get the data. See [API requests](#api-requests) for how a program does it.

| Option | What it does |
| --- | --- |
| **Create key** | Makes a key for one program. It is shown only once |
| **Show an example** | A request that is ready to copy |
| **Copy** | Copies the address **On this computer** or **From anywhere** |

A key has these settings:

| Option | What it does | At first |
| --- | --- | --- |
| **Name** | The program that will use it | Empty |
| **Workflows and scripts** | **All workflows**, or **Only chosen workflows** | All |
| **Profiles** | **All profiles**, or **Only chosen profiles** | All |
| **Works from anywhere** | Also over your domain. Without it, only programs on this computer can use the key | Off |
| **Send results to** (more options) | Tessera sends the data of each finished run to this address, so your program does not have to wait | Empty |
| **Requests per minute** (more options) | 1 to 6000 | 120 |
| **Key expires** (more options) | **Never**, or in 1, 7, 30 or 90 days | Never |

In the menu **…** of a key:

| Option | What it does |
| --- | --- |
| **Turn off**, **Turn on** | Stops the key, or lets it work again |
| **Replace the key…** | Makes a new one. The old one stops working at once |
| **Copy the signing secret** | For checking that a result comes from Tessera. Only with **Send results to** |
| **Delete…** | Removes the key, and stops what it is running |

#### Show an example

| Option | What it does | At first |
| --- | --- | --- |
| **Workflow or script** | What the example runs | |
| **Profile** | In which profile | |
| **Workflow ID** or **Script ID** | The ID that your program sends | |
| Language | **PowerShell**, **cURL**, **JavaScript** or **Python** | PowerShell, or cURL on a Mac |
| **Over your domain** | Uses the address of your domain | Off |
| **With a proxy** | Shows how to send a proxy for this one run | Off |
| **Only the data** | The answer is then only the data, without the description of the run | Off |

### Settings: AI models

Where the models for the chats come from. You pay the provider directly, with your own key.

| Option | What it does |
| --- | --- |
| **Add provider** | Connects one |
| **Provider** | **Claude (Anthropic)**, **OpenAI**, **Gemini (Google)**, **Ollama on this computer**, **LM Studio on this computer**, or **Other, OpenAI compatible** |
| **Name** | How it is called in Tessera |
| **API key** | From your account at the provider. It is stored encrypted. Models on your own computer need none |
| **Address** | Filled in for you, except for **Other** |
| **Models** | Opens the list of its models |
| **Edit…** | Changes the name, the key or the address |
| **Test and refresh models** | Checks the key, and reads the list of models again |
| **Remove** | Deletes the key from this computer |

What an assistant reads, including pages and screenshots, is sent to this provider.

#### Models and prices

Choose a model in the list to change these. To add a model that is not listed, type its ID in the search field.

| Option | What it does | At first |
| --- | --- | --- |
| **Price for input**, **Price for output** | For one million tokens, from the price list of the provider. They make costs visible in chats and reports | Empty |
| **Reading the cache**, **Writing the cache** | Prices for text that is read again | The same as input |
| **Context size in tokens** | Longer chats are shortened in time | 128,000 |
| **Can see pictures** | Whether it gets screenshots | Depends on the model |
| **Accepts an effort setting** | Shows **Effort** for its agents | Depends on the model |

### Settings: Plugins

Plugins add workflow steps, proxies, notifications or exports.

| Option | What it does |
| --- | --- |
| **Install…** | Installs a plugin that comes with Tessera. You see its permissions first |
| **Install from a file** | For a plugin from someone else. Install it only if you trust where it came from. **Read its code** shows what it does |
| The switch | Turns a plugin on and off |
| **Set up** | Its settings and permissions |
| **Update…** | Changes to the newer version |
| **Sign in**, **Sign out** | For plugins that need an account |
| **Send a test message** | For plugins that send notifications |
| **Import proxies** | For plugins that bring proxies |
| **Go back to …** | Brings back an earlier version |
| **Remove** | Deletes it with its settings |

A plugin can do only what you allow:

| Permission | What it covers |
| --- | --- |
| **Connect to the internet** | Only to the sites that are listed |
| **Read pages in workflows** | Address, title and text of the page a step works on |
| **Receive notifications** | Title and text of the notifications you choose for plugins |
| **Receive data you export** | Only when you start an export with it |

**The four plugins that come with Tessera:**

| Plugin | What it does | Its settings |
| --- | --- | --- |
| **JSON export** | Saves the tables of the reports as JSON | None |
| **Page wording** | Adds the workflow step **Check wording** | None |
| **Proxy list from an address** | Imports proxies from the link that your provider gives you | **Address of the list**. **Type, if the list does not say** (HTTP at first). **Header for the key** (`Authorization` at first) and **API key**, if the provider needs one |
| **Webhook messages** | Sends notifications, and adds the workflow step **Send message** | **Webhook address**. **Format**: **Slack** at first, **Discord**, **Microsoft Teams** or **Your own server (JSON)**. **Bearer token**, if your own server asks for one |

### Settings: Resources

What the open browsers need. There is nothing to set here.

| What you see | Meaning |
| --- | --- |
| **Open browsers** | How many, and the limit |
| **Memory of browsers**, **Processor** | All open browsers together, also over time |
| **Free memory** | What the computer has left |
| **Tessera itself** | What Tessera needs without the browsers |
| The list | Memory, processor, tabs, processes and time for each open browser |
| **Keeps growing** | This browser uses more and more memory. Close it and open it again |
| **Close**, **Close all browsers** | Closes one, or all |

### Settings: Activity

What happened: launches, proxy problems, sign-ins, and what agents and people did.

| Option | What it does | At first |
| --- | --- | --- |
| Source | Shows everything, or only one profile or agent | All profiles and agents |
| Level | **All levels**, **Info**, **Warnings** or **Errors** | All levels |
| **Clear** | [Deletes the logs](#clear-the-logs) | |
| **Load older** | Shows earlier entries | |

Click an entry to see more, if it has details.

### Settings: Updates and about

| Option | What it does | At first |
| --- | --- | --- |
| **Check for updates** | Asks GitHub for a new version | |
| **Check by itself** | Asks every six hours. Nothing is installed until you choose it | On |
| **Update** | Shows what is new. **Update now** downloads it, closes Tessera and opens the new version. Your data stays | |
| **Restart and update**, **Later** | Appear when the download is complete. **Later** keeps it for the next time | |
| **Version**, **Google Chrome**, **Chrome for Testing** | Which versions you have | |
| **Project**, **Open on GitHub** | Opens the page of Tessera | |
| **Data folder** | Where your data is stored | |
| **Application log** | **Open the folder** shows technical messages, for finding a problem | |
| **View GitHub profile** | Opens the page of the person who makes Tessera | |

The copy that runs without installing cannot replace itself. **Open the download** gets the new version: close Tessera, and unpack it over the old folder.

---

## API requests

A program sends the ID of a workflow or script. Tessera runs it in a profile and answers with the data.

```bash
curl -X POST 'http://127.0.0.1:47831/v1/run/WORKFLOW_ID' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"profile": "P-0001"}'
```

The address is under [Settings, API](#settings-api). Over your domain it is `https://tessera.example.com/v1/run/WORKFLOW_ID`. Call it from a server or a program, not from the code of a web page.

### What a request can say

| Field | What it does | If you leave it out |
| --- | --- | --- |
| `profile` | Code or ID of the profile, such as `P-0001` | Works if the workflow is assigned to exactly one profile, or the key may use only one |
| `profiles` | Several profiles instead of one, at most 100. The answer is then `{"runs": [...]}` | |
| `variables` | Your own values, by name. Secret ones can be set only in Tessera | The saved values |
| `proxy` | A proxy for this run only: `http://user:password@203.0.113.5:8080`, or with `https://`, `socks4://` or `socks5://` | The connection of the profile |
| `wait` | How many seconds to wait for the data. `0` answers at once. At most 600 on this computer, and 90 over a domain | 60 |

- Add `?only=data` to the address to get nothing but the data.
- Add the header `Idempotency-Key` with a text of your own, such as an order number, to send a request again safely. The same request with the same text runs only once.

**A proxy for each request.** Each request can have another one. It is tested first. If it does not work, the run fails, and no other connection is used. Requests for the same profile run one after the other, so use different profiles for requests that have to run at the same time.

### Answers

```json
{
  "id": "RUN_ID",
  "status": "succeeded",
  "finished": true,
  "workflow": { "id": "WORKFLOW_ID", "name": "Read open orders" },
  "profile": { "id": "PROFILE_ID", "name": "Shop one" },
  "proxy": null,
  "data": { "orders": [{ "number": "1048", "total": "49.00" }] },
  "error": null,
  "attempt": 1,
  "durationMs": 2575
}
```

`queuedAt`, `startedAt` and `finishedAt` are left out here. `data` is what the workflow found, or what the script gave back.

| Status | Meaning |
| --- | --- |
| 200 | Finished. For several profiles, look at the `status` of each |
| 202 | Not finished in time. It goes on. Ask for the data later |
| 400 | Something in the request is wrong. The message says what |
| 401 | The key is missing, wrong, turned off or expired |
| 403 | The key does not work over the domain, or the request came from a web page |
| 404 | The key knows no such workflow, script, profile or run |
| 409 | The `Idempotency-Key` was used for another request |
| 422 | It ran and failed, or was stopped. `error` says why, and at which step or line |
| 429 | Too many requests in a minute, or 1,000 runs of this key are not finished |

### All addresses

| Address | What it does |
| --- | --- |
| `POST /v1/run/ID` | Runs a workflow or script |
| `GET /v1/runs/RUN_ID` | One run and its data. `?wait=60` waits until it is finished |
| `GET /v1/runs/RUN_ID/logs` | What it did, line by line. `?after=LINE_ID` gives only later lines |
| `POST /v1/runs/RUN_ID/stop` | Stops it |
| `GET /v1/runs` | The runs of this key, the newest first. `?workflow=ID`, `?limit=50`, `?before=RUN_ID` |
| `GET /v1/workflows` | The workflows and scripts of this key, with their IDs and values |
| `GET /v1/profiles` | The profiles of this key |
| `GET /v1/me` | Checks the key |
| `GET /v1/openapi.json` | A description for tools such as Postman |

### Results sent to you

With **Send results to**, Tessera sends each finished run to your address as a `POST`, with the same content as an answer. If your address does not answer in 15 seconds, Tessera tries four more times in about 13 minutes.

| Header | What it is |
| --- | --- |
| `X-Tessera-Run` | The ID of the run. The same result can arrive twice, so use it to recognize it |
| `X-Tessera-Signature` | `t=TIME,v1=SIGNATURE`. The signature is the HMAC SHA-256 of `TIME.BODY` with the signing secret of the key, in hex |

---

[Back to the front page](README.md)
