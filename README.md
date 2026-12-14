# dg-christmas
all downers wants for christmas


This is a ridiculous project.  And, I've had a lot of fun.  

16 bit christmas theme.
Added mp3s on 12/13/26.  

Pledge backend here:  https://docs.google.com/spreadsheets/d/1iJQvivj5xLggSXxDyOvZRCx3rABKq4I7_eGZC_SHefU/edit?usp=sharing

# All Downers Grove Wants for Christmas Is... (A Bronze Macho Man Statue at Main Street Station in 2027)

[![16-Bit Civic Pride](https://img.shields.io/badge/Civic%20Pride-60515%20%2B%2060516-d92626?style=for-the-badge)](#)
[![Pledge Status](https://img.shields.io/badge/Money%20Collected%20Today-%240.00-ffd447?style=for-the-badge&labelColor=091a13)](#)
[![Architecture](https://img.shields.io/badge/Tech%20Stack-Static%20HTML%20%2B%20Sheets%20%2B%20Chaos-1d6b43?style=for-the-badge)](#)

## What on Earth Is This?

On a normal December in Downers Grove, Illinois (ZIP codes `60515` and `60516`), people ask Santa for sweaters, gift cards, or a quiet morning commute on BNSF.

This website proposes something far more serious: **a bronze statue of Randy "Macho Man" Savage on the Northside of the Main Street Train Station in 2027**, backed by non-binding fundraising pledges.

## How Did This Silly Thing Get Built?

A non-exhaustive log of the completely reasonable engineering decisions behind a website about a holiday wrestling statue:

* **Wider Box, Zero Lid, Maximum Pixel Squares:** Spent real human hours widening the open gift box, evicting the box lid so bronze Macho Santa could rise cleanly, adding an equalizer badge next to his head, and sprinkling tiny pixel squares around him like 16-bit confetti.
* **The Five-Clip Soundboard & Rogue Pledge Audio:** Built a multi-track sound rotation (`oh-yeah.mp3`, `clip-2.mp3`, `clip-3.mp3`, `clip-4.mp3`, `clip-5.mp3`) with lightning bolts dropping on every tap, followed by a dedicated pledge sound (`pledge-locked.mp3`) that occasionally plays hard to get right when someone locks in a fake-not-fake-but-zero-dollars-today commitment.
* **Ten Lines of Weaponized Holiday Lore:** Wrote a shuffle deck comparing a bronze Randy Savage monument to the Rockefeller Center tree, the Bronze Fonz, Naperville’s lack of former Intercontinental Champions, and Festivus Feats of Strength.
* **Group Chat Sabotage (With Consent):** Added a message shuffler and `sms:` link generator designed to drop mysterious holiday links into 60515/60516 group threads without spoiling what’s inside.
* **Analytics & Search Console Adventures:** Hooked the site up to GitHub Pages, pointed a custom domain at it, generated `sitemap.xml` and `robots.txt` for Google Search Console, tangled briefly with a Google Tag Manager ID (`GTM-NH8D55Q6`) before locking onto GA4 (`G-DEYZPT3RYG`), wired up custom events (`present_opened`, `macho_sound_tap`, `lore_shuffled`, `group_chat_shuffled`, `group_chat_shared`, `link_copied`, `pledge_submitted`), and watched them light up in Realtime.
* **Google Sheets Pledge Backend:** Connected the pledge form to a Google Apps Script Web App so supporters can lock in pledges without handing over a dime upfront.

## Tech Stack

* **Frontend:** Single-file static `index.html` (16-bit CRT scanlines, twinkling lights, pixel snow, SVG box geometry, inline pixel favicon, Open Graph tags for iMessage/SMS previews)
* **Hosting:** GitHub Pages + custom domain (`https://alldownerswantsforchristmas.com/`)
* **Pledge Ledger:** Google Apps Script + Google Sheets
* **Analytics & Indexing:** Google Analytics 4 (`G-DEYZPT3RYG`), `sitemap.xml`, and `robots.txt`

## Local Setup (For Brave Souls)

1. Clone this repository.
2. Make sure `index.html`, `macho-santa.png`, `oh-yeah.mp3`, `clip-2.mp3`–`clip-5.mp3`, and `pledge-locked.mp3` live in the root folder.
3. Open `index.html` in a browser, click the present, and try not to grin.

## Disclaimer

This is a community holiday project from the **Macho Monument Movement** in Downers Grove, IL. Pledges are expressions of support. No money is collected on this page today.

But...as always...the cream still rises to the top.

###
