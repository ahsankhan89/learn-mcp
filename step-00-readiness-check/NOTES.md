# Step 00 notes: Are You Ready? Readiness Check

> Claude set up this page from my chat answers. Words in quotation marks are mine. "Corrected" lines are what Claude explained to me.

## My tool versions

| Tool | Office PC | Home PC |
| --- | --- | --- |
| Node.js | 24.22.3 | 26.15.0 |
| npm | 11.19.1 | 11.21.3 |
| git | 2.54.0 | 2.49.0 |
| cf (Cloudflare CLI) | not checked yet | 1.4.0 |

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Passed once this file's commit and the `step-00-done` tag show on my GitHub fork | No lesson named |
| 2. The terminal | Yes | No lesson named |
| 3. Reading TypeScript | With help | No lesson named |
| 4. HTTP, JSON and APIs | Yes, on a later try | No lesson named |
| 5. SQL basics | With help | No lesson named |
| 6. Keeping secrets safe | Yes | No lesson named |
| 7. Working with Claude in a Claude project | Yes: GitHub Desktop showed only this file in Changes, and only teacher commits in History | No lesson named |

When Claude asked if I read anything extra for the checks, I said: "Yes about claude setting how to push what to not push"

## My answers

### Check 2: the terminal

- My answer, on why a new window prints nothing: "it prints nothing because echo value save in a a window where its variable saves"

### Check 3: reading TypeScript

- My first answers: "i don't know", then "await is a use before fetch because javascript is multi thread language so data comes then any oprations do". For the 404 question: "server not running".
- After help: "quantity stops it because qantity is an integer and here 2.5 is floating value and the answer is error number"
- Corrected:
  - 2.5 fails validation, so no request is sent. The function returns `ok: false` and a message, not an error number.
  - `await` waits for the promise that `fetch` returns. JavaScript runs my code on one thread, not many.
  - A 404 means that the service did answer. The function returns "Stock service answered 404".

### Check 4: HTTP, JSON and APIs

- First try: "status code is 403, content-type is application/json, i don't find value of default branch, if repo not finds it sends 404"
- Later try: "it's 200", and "it shows main and 404 means not found"
- On the Bearer key: "if some one copied my bearer key so they could use my mcp"
- Corrected: I mixed up 403 and 404. 403 means the request was refused. 404 means the thing was not found.

### Check 5: SQL basics

- First try: "Lahori traders 500 and karachi foods 50". I named customer ID in orders as the foreign key, which was right.
- Second try: "if we remove where lahori traders will come and if we change total > 250 then karachi foods come because lahori traders have 50 sale"
- Corrected:
  - The original query returns only Karachi Foods, 500. I had swapped the names.
  - Without `WHERE`: Karachi Foods 500 and Lahore Traders 50.
  - With `total > 250`: Karachi Foods 300.
  - `WHERE` removes rows before `GROUP BY` adds them up.

### Check 6: keeping secrets safe

- Where secrets live: "in my pc it saves secret key in dev.vars and in cloudflare it save in cf- secerets cloudflare"
- On a fresh clone: ".dev vars will not on my PC it is in gitginore and it not push on github"
- If I leak a key: "i will go and reset the key"
- To remember: replace the leaked key first. Deleting the commit is not enough, because someone may already have copied the key.

### Check 7: working with Claude in a project

- My guess: "server should run on cloud so if PC shutdown then ChatGPT or claude not reach"
- What the `build-mcp-server` skill said: a remote server over HTTP, which matches my guess.
- I read Claude's plan and said yes before it started.
- What Claude could use in the thread: auto mode, my `D:\AI PROJECT\learn-mcp` folder, and my Gmail, Google Calendar, Notion and Claude Docs connections. The GitHub plugin's sign-in had expired.
- Could a push still happen by mistake, even if I told Claude never to push? After an example from Claude, my answer: "Claude can do a mistake because he is a helper"
- Claude added: the mistake is possible because the GitHub sign-in saved on my PC still gives access. An instruction asks; limiting access is what prevents it.

## Reflection

- What I learned: I have Learn SQL some understanding of github how to secure keys dev.vars file introduction of MCP,JSON
- What was hard, and how I got past it: nothing was much hard it looks easy
- What I will learn next on my own: How to create MCP,Deploying MCP
