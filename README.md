# NoPop Slice Splash (Android)

A cheerful, family-friendly fruit-slicing arcade game for Android: swipe to
slice the fruit as it flies up, chain combos, grab golden fruit, and never
slice the spiky bombs. **15 timed levels across 3 themes, plus an endless
Arcade mode.** Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the middle
of your game, no accounts, no lives timers, no energy, and no network needed.
They work fully **offline** and never interrupt play to sell you something.
Slice Splash is part of the NoPop family; every NoPop title keeps this
promise.

## Features

- **15 timed levels in 3 themes** (5 levels each): Orchard Morning, Tropical
  Beach and Sunset Market. Levels run 45–75 seconds with rising target
  scores, faster fruit and more bombs. Finish a level to unlock the next;
  locked levels are greyed out with a lock. Progress, stars and best scores
  are saved on-device, and any unlocked level can be replayed at any time.
- **Stars**: ★ for reaching the target, ★★ for target × 1.4, ★★★ for
  target × 1.8. Reaching the target does not end the level early — you keep
  slicing until the timer runs out, so every extra point counts towards
  more stars.
- **Endless Arcade mode**: 3 lives, rising speed. You lose a life when a
  fruit falls unsliced or you slice a bomb. Your best Arcade score is saved.
- **Slicing feel**: swipe (or two-finger swipe) to cut fruit into two halves
  with juice splashes and score popups right where you slice. Slicing 3 or
  more fruit in one swipe earns a combo bonus; a rare **golden fruit** is
  worth 50 points. A **spiky bomb** costs 50 points in levels (and a life in
  Arcade) — it is big, dark and sparking, so you can always spot it.
- **Kid-forgiving levels**: missing a fruit in a level only breaks your
  combo. The only way to fail a level is to run out of time below the
  target, and retrying is always free.
- **Look & feel**: eight hand-drawn fruit (apple, orange, watermelon, kiwi,
  lemon, plum, pineapple, strawberry), themed backgrounds, a glossy menu and
  level select with stars and locks, and a small dimmed corner HUD (score,
  target, time, lives) — no popups in the middle of the screen during play.
  The pause screen only appears when you tap pause; the complete screen
  appears only after a level ends.
- **Touch-first**: multi-touch swiping, haptic feedback, and synthesized
  sounds (swishes, splats, combo chimes) with a mute toggle. No zoom, no
  scrolling, no network, no external assets.

## How to play

1. Tap **Play** to continue at your furthest unlocked level, pick any
   unlocked level from **Levels**, or tap **Arcade** for endless play.
2. **Swipe** across the flying fruit to slice it. Fast, long swipes slice
   best, and you can swipe with two fingers at once.
3. Slice 3+ fruit in one swipe for a combo bonus. Golden fruit = 50 points.
4. Never slice the spiky bomb. In levels, reach the target before time runs
   out; in Arcade, protect your 3 lives.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/SliceSplash-v1.0.apk`.

## Install

[⬇ Download SliceSplash-v1.0.apk](https://github.com/minhasar/slice-splash-android/releases/download/v1.0/SliceSplash-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. The game then runs fully offline with no account and no ads.
New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.
