# SpookyPass — HTB Rev (Very Easy) — my first ever CTF writeup

**Challenge:** SpookyPass (Hack The Boo 2024, Reversing, Very Easy)
**Solved by:** r8thi
**XP:** 100
**Actual difficulty for a first-timer:** felt like 500

---

## real talk before the writeup starts

Everyone calls this challenge "very easy" and yeah, looking back, it is. But when you're doing your literal first CTF ever, "very easy" doesn't mean easy — it means you don't even know what tool you're supposed to be missing. I went in blind, got absolutely wrecked by basic stuff, and this writeup is me being honest about that instead of pretending I just "reversed the binary" like some pro.

If you're also doing your first rev chall and feel dumb — you're not. Nobody tells you this stuff, you just have to hit the wall once.

---

## the setup

Downloaded the challenge zip from HTB. Simple enough right? Wrong. First wall, immediately:

```
7z x SpookyPass.zip
```

→ asks for a password.

I had no idea zips could even need a password to extract, let alone that HTB puts one on literally every single download. Spent actual time trying to brute force it, thinking it was some hidden puzzle. It wasn't. Turns out HTB just locks every challenge zip with the same password: `hackthebox`. That's it. Not a clue, not a trick, just... infrastructure. Nobody tells you this the first time and you feel like an idiot when you find out.

```
7z x SpookyPass.zip -phackthebox
```

Got a folder called `rev_spookypass`, with one file inside called `pass`.

## wall #2: what even is this file

Opened it, saw garbage. Full of weird symbols, null bytes, random characters. Renamed it, tried opening it directly, tried running it directly on Windows — nothing worked. Turns out it's an **ELF binary** — a Linux program. Windows literally cannot run it, same way you can't open an `.exe` on your phone. I did not know this distinction existed before this challenge.

## wall #3: WSL

Had to install/use WSL (Windows Subsystem for Linux) just to have an actual Linux environment to run the file in. Before this I thought WSL was some dev-only thing programmers used for fun. Nah — it's literally a full Linux system living inside Windows, and it's the only way to run a Linux binary if you're not dual-booting or on a VM.

```
wsl
cd /mnt/d/jate/.../rev_spookypass
```

## wall #4: reading the binary without running it

The actual "reversing" part. Ran:

```
strings pass
```

This dumps every human-readable piece of text hidden inside the compiled program. Scrolled through a wall of function names (`fgets`, `strcmp`, `printf`, etc) and eventually found:

```
Before we let you in, you'll need to give us the password:
s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
```

Right there. Plaintext. No encryption, no obfuscation, nothing. The password the program checks against was just sitting in the compiled binary in plain english. That `strcmp` in the function list was the giveaway — a plain string comparison means the actual string has to exist somewhere in the file for the program to compare against.

**The lesson that actually matters:** hardcoding secrets into a compiled binary is not "hidden," it's just sitting there for anyone with `strings` to read. No hacking skill needed. This is a real vulnerability class, not just a CTF trick.

## wall #5 (the dumbest one): thinking the password WAS the flag

Found the password, got excited, wrapped it as `HTB{s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5}`, submitted it.

Wrong. Instantly wrong.

Turns out the password just unlocks the program — you have to actually **run** the binary, type the password in when it prompts you, and only then does the *running program* print the real flag as a separate string. Reading a file and executing a file are two completely different things and I did not understand that distinction going in.

```
chmod +x pass
./pass
```

Typed in `s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5` → got "Welcome inside!" → and only then, the actual flag.

Flag was also hiding in the `strings` output the whole time btw — further down, spelled out one character per line, past all the GCC compiler version noise. Would've found it there too if I'd scrolled far enough the first time.

## flag

```
HTB{un0bfu5c4t3d_5tr1ng5}
```

Which, in hindsight, is literally the flag telling you what the vuln was — unobfuscated strings. The challenge name spoiled the lesson the whole time and I didn't clock it till after.

---

## what I actually walked away knowing

- `strings <binary>` → pulls readable text out of a compiled file, no execution required
- Compiled ≠ encrypted. If a program does a plain `strcmp`, the secret it's comparing against has to exist somewhere in the file in plain text
- WSL exists so Windows can run Linux programs — different OS, different rules
- Reading a file's contents and running it as a program are not the same action
- HTB zips are always locked with `hackthebox` — every single time, not part of the challenge
- The "very easy" tag means easy for someone who already has the tools installed and knows the basic flow. First time through, none of that is obvious, and that's fine

First CTF down. It was ugly, I got stuck on stuff that had nothing to do with actual reversing, and I'm writing it up anyway because that struggle is the part nobody puts in writeups.