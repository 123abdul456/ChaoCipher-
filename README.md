# Chaocipher

A small web app to encrypt and decrypt messages with the Chaocipher. I built this because I wanted to actually see how the cipher works, not just get an answer back.

Open `Chaocipher.html` (or `index.html`) in a browser and that's it. No build step, no server, nothing to install.

## How to use it

1. Type your message in the box.
2. Pick **Encrypt** or **Decrypt**.
3. The result updates as you type. Copy it with the copy button.

You can also change the two starting alphabets if you want to try your own setup. The page checks that each one has 26 different letters, A to Z.

There is a step-by-step mode too. It goes through your message one letter at a time so you can watch both alphabets move after every letter. That was the part I found most interesting.

## How the Chaocipher works

It uses two alphabets, a left one and a right one. They start like this:

- Left (cipher): `HXUCZVAMDSLKPEFJRIGTWOBNYQ`
- Right (plain): `PTLNBQDEOYSFAVZKGJRIHWXUMC`

To encrypt a letter, find it in the right alphabet and take the letter in the same spot from the left alphabet. Then both alphabets get shuffled — the letter you just used gets moved around — so the same letter almost never encrypts to the same thing twice.

Decrypting is the same thing in reverse. Find the letter in the left alphabet, take the matching one from the right.

Spaces and punctuation are left alone, unless you turn that option off.

## Example

Plaintext:

```
WELL DONE IS BETTER THAN WELL SAID
```

Ciphertext:

```
OAHQ HCNY NX TSZJRR HJBY HQKS OUJY
```

Decrypting that gives you the original message back.

## Run it locally

Just open the file in your browser:

```
Chaocipher.html
```

Or, if you want to serve it:

```bash
python3 -m http.server
```

then go to http://localhost:8000

## A bit of history

The Chaocipher was invented by John F. Byrne in 1918. He spent years trying to get people interested in it, but it never really caught on. The cool thing about it is that the alphabets keep changing as you go, which makes it a lot harder to crack than a normal substitution cipher where every A is always the same letter.

## Files

- `Chaocipher.html` — the whole app in one file (HTML, CSS, JavaScript)
- `index.html` — same page, so GitHub Pages can serve it
- `README.md` — this file
