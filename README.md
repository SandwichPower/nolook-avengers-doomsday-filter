# Avengers: Doomsday — NoLook Spoiler Filter

Still have not seen *Avengers: Doomsday* and trying to survive the internet without having the whole film spoiled in a thumbnail, a headline or a careless post?

This repository contains **Doomsday.nolook**, a ready-made spoiler filter for [NoLook](https://itszedk.com/nolook), the free and open-source content blocker created by [ItsZedK](https://github.com/ItsZedK). NoLook blurs posts and videos that mention the words you choose, so you can keep scrolling with a much smaller chance of seeing something you were saving for the cinema.

I made this filter because I have not seen the film yet and I wanted something stronger than blocking a single hashtag. Spoilers rarely arrive neatly labelled. Sometimes they hide behind a character name, a vague reference to the ending, a post-credits discussion, or a post written in another language. This filter therefore combines direct keywords with context-sensitive spoiler words, in both **English and Italian**.

## Download

Download the filter file from this repository:

**[Download Doomsday.nolook](Doomsday.nolook)**

If GitHub opens the file as text instead of downloading it, use the download button on the file page and make sure the saved file keeps the **.nolook** extension.

## What the filter contains

The exported block is called **Doomsday**. It is enabled by default, uses **blur mode**, and is set to stay on at all times. It does not block whole websites or apps, and it does not use a lock or a schedule. The idea is simple: blur anything that looks relevant, then switch the block off once you have finally seen the film.

In total, it contains:

- **10 keywords**
- **16 spoiler words**
- **18 topic words**

### Keywords

These are the direct terms. If a post or video mentions one of them, NoLook should blur it:

```text
Doom*
Avenger*
Marvel*
MCU
Dottor Destino
Robert Downey Jr
RDJ
Infinity Vision
Secret Wars
Russo*
```

The asterisk is a wildcard. For example, `Doom*` is there to catch variations beginning with “Doom”, while `Avenger*` and `Marvel*` cover the obvious related forms without needing a separate entry for every version.

Yes, `Avenger*`, `Marvel*` and `MCU` are deliberately aggressive. For a day or two, I would rather hide some harmless Marvel posts than risk the one post that gives away the ending. If that is too much for you, remove those three after importing the filter and keep the narrower terms.

### Spoiler words

These words are too general to block on their own. “Finale” or “returns” could belong to almost anything. NoLook therefore treats them as spoiler words that need context: they matter when they appear alongside a topic word or one of the main keywords.

```text
spoil*
leak*
ending
finale
post-credit
post credit
cameo
muore
morti
deaths
dies
killed
ucciso
sorpresa
ritorna
returns
```

The list mixes English and Italian because spoilers do not respect language settings. A post does not need to say “Avengers: Doomsday” in full if it combines a familiar character with a word such as “ending”, “cameo”, “muore” or “ritorna”.

### Topic words

These provide the context for the spoiler words above:

```text
Doom*
Avenger*
Marvel*
MCU
Destino
Secret Wars
Thor
Loki
Spider-Man
Iron Man
Captain America
Fantastici Quattro
Fantastic Four
X-Men
Multiverso
Multiverse
Thanos
Kang
```

This is the safety net for posts that avoid the film title but still talk around it. A general word such as “finale” should pass on its own; “finale” next to a relevant Marvel topic is exactly the sort of thing this filter is meant to catch.

## How to use it

1. Install NoLook from [itszedk.com/nolook](https://itszedk.com/nolook). The browser extension is the recommended option where possible.
2. Download **Doomsday.nolook** from this repository.
3. Open NoLook and use its import/open-file option to select **Doomsday.nolook**. The exact wording may vary slightly between the extension, the desktop app and the Android app.
4. Check that the imported **Doomsday** block is enabled.
5. Browse as normal. Matching posts and videos should be blurred rather than shown in full.
6. After you have seen the film, disable or delete the block. Otherwise, the broader Marvel terms will keep hiding perfectly harmless posts.

If you use NoLook on more than one device, you can move the same `.nolook` file to the other device, or use NoLook’s QR-code pairing where available. The official site explains that blocks can be kept in sync by QR code on the same Wi-Fi network, or moved with a `.nolook` file.

## Customising the filter

This is a starting point, not a sacred text. Open the block in NoLook and adjust it to suit your own tolerance for risk:

- Remove `Avenger*`, `Marvel*` and `MCU` if you only want the narrower Doomsday terms.
- Add character names, actor names or phrases in your own language.
- Add whole sites or sections if you want a stricter “bunker mode”. For example, some people may prefer to avoid particular subreddits, short-form video feeds or spoiler-heavy sites until after their screening.
- Add allowed accounts only if you fully trust them not to post spoilers. Personally, I would leave that list empty until after the film.
- Turn the block into a locked block in the app if you know you will be tempted to peek.

The `.nolook` file is plain JSON, so you can also open it in a text editor and inspect exactly what you are importing before you use it. There is nothing hidden in it beyond the block settings and word lists described above.

## Important limitations

No spoiler filter can promise perfect protection.

NoLook works from text. That means a thumbnail, image, meme or video frame containing a spoiler may still slip through if the surrounding title, caption or post text does not contain a matching word. Short-form video feeds are especially risky because the image or clip may appear before you have read anything at all.

The Android app also deserves a specific warning. NoLook’s Android version is still described by its creator as experimental, and it relies on Android’s accessibility service, which can be slower to update than the browser extension. If you can use the extension on a computer, do that. On your phone, treat the filter as a helpful layer of protection rather than an excuse to scroll carelessly through every feed.

Finally, this filter is intentionally broad. It will hide some posts that are not spoilers at all. That is the trade-off: a little inconvenience for a short period, in exchange for going into the cinema as blind as possible.

## Why I made it

Opening weekends are brilliant, but they are also when the internet becomes a minefield. Not everybody can see a film on the first day. Work, family, tickets, travel and ordinary life get in the way, yet the discussion starts immediately and the algorithm does not care whether you have had your chance to watch it.

This filter is for anyone in that position. Import it, keep your head down, enjoy the film properly, and then come back and join the conversation afterwards.

## Credits

NoLook was created by **ItsZedK**. This repository only contains a community-made filter for use with NoLook; it is not an official NoLook, Marvel or Disney release, and it is not affiliated with them.

If the filter helps you reach your screening unspoiled, consider thanking ItsZedK and sharing the repository with somebody else who is still dodging spoilers.

**Good luck, stay spoiler-free, and enjoy the film.**
