# Step-by-Step Setup Guide

This guide walks you through setting up the AI Capture shortcut on your iPhone. Take it one section at a time — no coding knowledge needed.

---

## Overview of What You'll Set Up

You need four things before building the shortcut:

1. **An Anthropic API key** — lets the shortcut use Claude AI to classify your notes
2. **A Todoist API key** — lets the shortcut create tasks in Todoist
3. **A Notion integration token** — lets the shortcut save notes to Notion
4. **A Notion database** — a specific page in Notion where your memories will be stored

Then you'll build the shortcut itself in the **Shortcuts** app on your iPhone.

---

## Part 1 — Get Your Anthropic API Key

This key lets the shortcut talk to Claude AI.

1. On your iPhone or computer, go to: **https://console.anthropic.com**
2. Sign up for a free account (you can use Google or email)
3. Once logged in, tap/click **"API Keys"** in the left sidebar
4. Tap **"Create Key"**
5. Give it a name like `AI Capture`
6. Copy the key — it looks like `sk-ant-api03-...`
7. **Save it somewhere safe** (like in your iPhone Notes app) — you won't be able to see it again

> **Note:** You'll need to add a small amount of credit (like $5) under "Billing" to use the API. At roughly $0.001 per note, $5 will last you thousands of captures.

---

## Part 2 — Get Your Todoist API Key

1. Open **Todoist** on your iPhone
2. Tap your profile picture (top left)
3. Tap **Settings**
4. Tap **Integrations**
5. Scroll down to **"API token"**
6. Tap **Copy to clipboard**
7. Paste it into your Notes app alongside your Anthropic key

---

## Part 3 — Set Up a Notion Database

You need a dedicated "Memories" database in Notion where your remembered items will be saved.

### 3a. Create the database

1. Open **Notion** on your iPhone
2. Tap the **+** button to create a new page
3. Give it a title like `AI Memories`
4. Tap the body of the page, then tap the **/** (slash) command
5. Type `database` and select **"Table - Full page"**
6. You now have a table/database. Leave the default **"Name"** column — that's all you need

### 3b. Get the database ID

1. On your iPhone in Notion, open the `AI Memories` database you just created
2. Tap the **...** (three dots) in the top right
3. Tap **"Copy link"**
4. Paste that link into your Notes app — it will look something like:
   `https://www.notion.so/yourname/abc123def456...?v=...`
5. The database ID is the long string of letters and numbers **between the last `/` and the `?`**
   - Example link: `https://www.notion.so/AI-Memories-**abc123def456ghi789jkl012**?v=xyz`
   - Your database ID would be: `abc123def456ghi789jkl012`
6. Copy just that ID portion into your Notes app

### 3c. Create a Notion Integration

1. On your computer or iPhone browser, go to: **https://www.notion.so/my-integrations**
2. Click **"+ New integration"**
3. Give it a name like `AI Capture`
4. Under **"Associated workspace"**, select your workspace
5. Click **"Submit"**
6. On the next page, copy the **"Internal Integration Token"** — it starts with `secret_`
7. Save it in your Notes app alongside the others

### 3d. Connect the integration to your database

1. Go back to your `AI Memories` database in Notion
2. Click the **...** (three dots) in the top right
3. Click **"Connections"** (or "Add connections")
4. Search for your integration name (`AI Capture`) and click it
5. Click **"Confirm"**

> Now your integration has permission to add notes to this database.

---

## Part 4 — Build the Apple Shortcut

Open the **Shortcuts** app on your iPhone. Tap the **+** button in the top right to create a new shortcut.

Tap the name at the top and rename it to: **AI Capture**

Now add these steps in order by tapping **"Add Action"** and searching for each action by name:

---

### Step 1 — Dictate Text

- Search for: `Dictate Text`
- Add it. This will open the microphone when you run the shortcut.
- Leave all settings as default.

---

### Step 2 — Set a Variable

- Search for: `Set Variable`
- Set **Variable Name** to: `MyNote`
- Set **To**: tap the field and select **"Dictated Text"** (from the previous step)

---

### Step 3 — Get Contents of URL (Claude AI)

This step sends your note to Claude AI for classification.

- Search for: `Get Contents of URL`
- Tap the URL field and type exactly:
  ```
  https://api.anthropic.com/v1/messages
  ```
- Tap **"Show More"**
- Set **Method** to: `POST`
- Under **Headers**, tap **"Add new header"** and add these two headers:

  | Key | Value |
  |-----|-------|
  | `x-api-key` | *(paste your Anthropic API key here)* |
  | `anthropic-version` | `2023-06-01` |
  | `content-type` | `application/json` |

- Set **Request Body** to: `JSON`
- Add the following JSON fields (tap "Add new field" for each):

  | Key | Type | Value |
  |-----|------|-------|
  | `model` | Text | `claude-haiku-4-5-20251001` |
  | `max_tokens` | Number | `256` |

- For `messages`, you'll need to add it as **Text** with the body type set to text. Tap **"Add new field"**, set the key to `messages`, change the type to **Text**, and enter this (replacing `[MyNote]` by tapping and inserting the variable):

  ```
  [{"role":"user","content":"You are a smart assistant. Decide if the user's note is something to DO (a task, errand, reminder, call, meeting) or something to REMEMBER (a name, fact, information, reference). Respond ONLY with valid JSON — no other text. Use this format: {\"destination\":\"todoist\",\"content\":\"task text here\"} for tasks, or {\"destination\":\"notion\",\"content\":\"note text here\"} for memories. User's note: "}]
  ```

  > After the colon and space at the end, tap the variable button (the blue circle with a +) and insert the **MyNote** variable, then close the bracket: `"]`

  **Full text should look like:**
  ```
  [{"role":"user","content":"You are a smart assistant. Decide if the user's note is something to DO (a task, errand, reminder, call, meeting) or something to REMEMBER (a name, fact, information, reference). Respond ONLY with valid JSON — no other text. Use this format: {\"destination\":\"todoist\",\"content\":\"task text here\"} for tasks, or {\"destination\":\"notion\",\"content\":\"note text here\"} for memories. User's note: MyNote"}]
  ```
  *(where MyNote is the orange variable chip)*

---

### Step 4 — Get Dictionary from Input

- Search for: `Get Dictionary from Input`
- The input will automatically be the result from Step 3. Leave it as is.

---

### Step 5 — Get Value for Key

- Search for: `Get Dictionary Value`
- Set **Key** to: `content`
- This pulls out the content array from Claude's response.

---

### Step 6 — Get Item from List

- Search for: `Get Item from List`
- Set to: **First Item**

---

### Step 7 — Get Value for Key (again)

- Search for: `Get Dictionary Value`
- Set **Key** to: `text`
- This gets the actual text Claude responded with.

---

### Step 8 — Get Dictionary from Input (again)

- Search for: `Get Dictionary from Input`
- This parses Claude's JSON response (the destination and content).

---

### Step 9 — Get Destination

- Search for: `Get Dictionary Value`
- Set **Key** to: `destination`
- Name this variable: tap **"Add to Variable"** → name it `Destination`

---

### Step 10 — Get Note Content

- Search for: `Get Dictionary Value`
- Set **Key** to: `content`
- Name this variable: tap **"Add to Variable"** → name it `NoteContent`

---

### Step 11 — If Statement (Route to Todoist or Notion)

- Search for: `If`
- Set the condition: **Destination** → **contains** → `todoist`

**Inside the "If" block — add the Todoist action:**

- Search for: `Get Contents of URL`
- URL: `https://api.todoist.com/rest/v2/tasks`
- Method: `POST`
- Headers:
  | Key | Value |
  |-----|-------|
  | `Authorization` | `Bearer ` *(then paste your Todoist API key — include the word Bearer and a space before the key)* |
  | `Content-Type` | `application/json` |
- Request Body: `JSON`
- Add field: Key = `content`, Type = Text, Value = insert the **NoteContent** variable

- After that, add: **Show Notification**
  - Title: `Added to Todoist`
  - Body: insert the **NoteContent** variable

**Inside the "Otherwise" block — add the Notion action:**

- Search for: `Get Contents of URL`
- URL: `https://api.notion.com/v1/pages`
- Method: `POST`
- Headers:
  | Key | Value |
  |-----|-------|
  | `Authorization` | `Bearer ` *(then paste your Notion integration token — include Bearer and a space)* |
  | `Notion-Version` | `2022-06-28` |
  | `Content-Type` | `application/json` |
- Request Body: `JSON`
- Add field: Key = `parent`, Type = **Dictionary**, Value = add a nested field with Key = `database_id`, Type = Text, Value = *(your Notion database ID)*
- Add field: Key = `properties`, Type = **Dictionary**, Value = add a nested structure:
  - Key = `Name`, Type = Dictionary → Key = `title`, Type = Array → one item: Dictionary → Key = `text`, Type = Dictionary → Key = `content`, Type = Text, Value = insert **NoteContent** variable

  > The Notion properties structure is the most complex part. See the "Notion Properties Tip" section below for an easier alternative approach.

- After that, add: **Show Notification**
  - Title: `Saved to Notion`
  - Body: insert the **NoteContent** variable

---

### Step 12 — End the If Block

Make sure there's an **End If** action at the bottom (Shortcuts adds this automatically).

---

## Notion Properties — Easier Alternative

If the nested Notion JSON structure is confusing in Shortcuts, you can use the **Text** body type instead of JSON for the Notion API call:

Set Request Body to **Text** and paste this, inserting the **NoteContent** variable where indicated:

```
{"parent":{"database_id":"YOUR_DATABASE_ID_HERE"},"properties":{"Name":{"title":[{"text":{"content":"NoteContent"}}]}}}
```

Replace:
- `YOUR_DATABASE_ID_HERE` with your actual database ID
- `NoteContent` with the orange NoteContent variable chip

Also change the header `Content-Type` to `application/json`.

---

## Add the Shortcut to Your Home Screen

1. In the Shortcuts app, tap the **...** on your AI Capture shortcut
2. Tap the **share** icon (box with arrow)
3. Tap **"Add to Home Screen"**
4. Give it a name and icon, then tap **"Add"**

Now you have a one-tap button on your home screen!

---

## Use It With Siri

Just say: **"Hey Siri, AI Capture"**

Siri will run the shortcut and start listening for your note.

---

## Testing It

Try these three examples:

| What you say | Where it should go |
|---|---|
| "Remember to buy dishwashing soap" | Todoist |
| "John Smith from the conference works at Acme Corp" | Notion |
| "Chat with Sarah about the marketing project" | Todoist |

---

## Troubleshooting

**"The shortcut failed" with no details:**
- Double-check your API keys are pasted correctly (no extra spaces)
- Make sure you added billing credit to your Anthropic account

**Items always go to one place:**
- Check that the Claude prompt text was entered exactly as shown
- Make sure the `Destination` variable is being set from the `destination` key (lowercase)

**Notion gives an error:**
- Confirm your Notion integration is connected to the database (Part 3d)
- Double-check the database ID — copy it fresh from the Notion URL

**The dictation doesn't start:**
- Make sure you've given the Shortcuts app microphone permission (iPhone Settings → Shortcuts → Microphone)

---

## Summary of Things You'll Need

Before you start building the shortcut, have these ready in a Notes document:

- [ ] Anthropic API key (`sk-ant-...`)
- [ ] Todoist API token
- [ ] Notion integration token (`secret_...`)
- [ ] Notion database ID (the long alphanumeric string from the URL)
