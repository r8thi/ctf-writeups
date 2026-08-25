# Flag Command — HTB Web (Very Easy) — 2nd CTF, still figuring my sh*t out

**Challenge:** Flag Command (HTB, Web, Very Easy)
**Solved by:** r8thi
**XP:** 100
**Vibe:** thought it was command injection for an hour, it was not command injection

---

## the setup

No file to download this time, unlike SpookyPass. Instead HTB gives you a **Target Host** — an IP and a port, like `154.57.164.73:31655`. That threw me off immediately because I had zero clue what that even meant. Turns out it means there's something actually *running live* on a server somewhere, and you connect to it instead of downloading a file.

First move, just poked it with curl:

```
curl 154.57.164.73:31655
```

Got back a full HTML page. Title said "Flag Command." So it's a website. Tagged "Web" on HTB too, so that checked out.

## the fake terminal / the annoying part

Opened it in a browser and it's styled like a spooky terminal — typing sound effects, green text, the whole horror-story vibe. It throws a wall of flavor text at you about waking up in a forest, some creepy dude muttering "Xclow3n," and tells you to type `start`.

Not gonna lie, I hated this part. It's a whole text-adventure game — pick a direction, walk through a story, get eaten by bees if you pick wrong. Felt like I was doing a Reddit choose-your-own-adventure post, not a hacking challenge. Typed a wrong option once and it actually clapped back with attitude ("You do realise its not a park where you can just play around"). The game has jokes, apparently.

## actually looking under the hood

Stopped playing story-mode and opened DevTools (F12) → Network tab. Typed a command in the game and watched what happened — and this is where it got real. Every single move I made in the "story" was firing off a real network request:

```
POST /api/monitor
```

with a body like:
```json
{"command": "HEAD EAST"}
```

So the "game" isn't just some local browser toy — every choice you make gets sent to a real server, and the server decides what happens next. That's the actual attack surface.

## the command injection rabbit hole

Since the endpoint was literally called `/api/monitor`, and the server headers showed it was running Python/Flask, my brain went straight to: *maybe this thing runs real system commands on the server, and I can sneak my own command in.* This is a real, legit vulnerability class called command injection, so it wasn't a dumb guess — but it also wasn't right here.

Tried:
```
curl -X POST .../api/monitor -d '{"command": "whoami"}'
curl -X POST .../api/monitor -d '{"command": "HEAD NORTH; whoami"}'
curl -X POST .../api/monitor -d '{"command": "HEAD NORTH && whoami"}'
curl -X POST .../api/monitor -d '{"command": "HEAD NORTH | whoami"}'
```

All of it — same exact response every time: `"What are you trying to break??"`. Dead end. Burned a good chunk of time here convinced I was one payload away from popping a shell. I was not.

## the cookie dead end

Next theory: maybe the server tracks what "step" of the story you're on using a session cookie, and curl (unlike a browser) wasn't sending it back, so every request looked like step zero to the server. Checked Response Headers for `Set-Cookie`.

Nothing. No cookie at all. Another dead end. But not wasted — it ruled something out and got me actually comfortable reading request/response headers instead of guessing blind.

## the actual find

Went back to basics — if the check isn't happening only on the server, maybe the frontend JavaScript itself has the logic. Opened DevTools → **Sources** tab, found `main.js` (the file actually firing the fetch requests, confirmed via the "Initiator" column in Network tab). Read through it properly this time instead of skimming.

Found this line:

```js
if (availableOptions[currentStep].includes(currentCommand) || availableOptions['secret'].includes(currentCommand)) {
```

Two things clicked:

1. `currentStep` is just a plain JS variable sitting in the browser. It's not tracked server-side at all — that's *why* my curl attempts kept failing, the frontend was the only thing gatekeeping which words even got sent anywhere.
2. There's a whole separate `'secret'` category of allowed commands, always valid no matter what step you're on.

Where does `availableOptions` come from? Traced it to:

```js
fetch('/api/options')
```

So I just... asked the server what commands it allows:

```
curl http://<ip>:<port>/api/options
```

And it handed back the entire command list, including:

```json
"secret": [
  "Blip-blop, in a pickle with a hiccup! Shmiggity-shmack"
]
```

A hardcoded cheat phrase. Sitting right there in a public API response. Sent it straight to `/api/monitor`:

```
curl -X POST .../api/monitor -d '{"command": "Blip-blop, in a pickle with a hiccup! Shmiggity-shmack"}'
```

And got the flag back immediately.

## flag

```
HTB{D3v3l0p3r_t00l5_4r3_b35t__t0015_wh4t_d0_y0u_Th1nk??}
```

The flag itself is basically taunting you — "developer tools are the best tools." Which, yeah. Fair.

---

## what I actually walked away knowing

- **Network tab** shows you every hidden request a page makes in the background — the "game" was really just a UI skin over a real API
- **Sources tab** lets you read a site's actual JavaScript, unminified logic and all — nothing running in your browser is truly private
- `curl` lets you replay any request manually with total control — you don't need to play through a UI if you can just talk to the API directly
- A "secret" check hidden in frontend JS isn't secret — if it ships to the browser, a user can read it
- Command injection was a reasonable first guess given the endpoint name and stack, but reasonable guesses still need testing, not assuming — I burned time on it because I didn't test the frontend logic first
- Dead ends (command injection, cookies) weren't a waste — each one ruled something out and taught me how to actually read headers/requests properly

Two CTFs down. First one was "read a binary," this one was "read a website's JS instead of clicking through it." Same instinct both times: don't trust what the interface shows you, go look at what's actually running underneath it.