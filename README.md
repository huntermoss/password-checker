# Password Strength Checker

A simple web tool that rates how strong a password is, estimates how long it would take to crack, and explains how to make it better.

**Live demo:** https://huntermoss.github.io/password-checker/

## What it does
- Rates passwords from **Very weak** to **Very strong** as you type
- Estimates **time to crack** for an offline attack at 10 billion guesses per second
- Shows a checklist for length, uppercase, lowercase, numbers, and symbols
- Flags patterns attackers try first:
  - Common passwords like `password` or `qwerty`
  - Leetspeak swaps like `P@ssw0rd`
  - Sequences like `abcd`, `1234`, or `asdf`
  - Repeated characters like `aaa`
- Runs entirely in the browser, so the password is never sent or stored anywhere

## How it works
1. **Entropy:** It figures out the character pool the password uses (lowercase 26, uppercase 26, numbers 10, symbols 33) and calculates `length x log2(pool size)`. That gives the number of "bits" of randomness.
2. **Penalties:** Real attackers don't guess randomly. They start with common passwords, word swaps, and keyboard patterns, so the score gets cut when those show up.
3. **Crack time:** `2^bits / 2 / guesses per second`. On average an attacker finds the password halfway through trying every option.

## What I learned
- Length matters more than complexity. A long passphrase beats a short password with symbols.
- Swapping letters for symbols (`@` for `a`) barely helps, because cracking tools already try those swaps.
- Why sites should hash passwords with slow algorithms like bcrypt. That makes the guesses per second number way smaller.

## Next steps
- Check against a full breached-password list (like the Have I Been Pwned API)
- Add a passphrase generator

## Built with
HTML, CSS, JavaScript
