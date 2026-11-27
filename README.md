<div align="center">

# 🏃 There Is Escape · *Kaçışı Var*

**A small Java Swing survival game. Pick a character, dodge everything, survive as long as you can.**

![Java](https://img.shields.io/badge/Java-17+-0c0702?style=for-the-badge&logo=openjdk&logoColor=ffb000)
![Swing](https://img.shields.io/badge/Swing-game-0c0702?style=for-the-badge&logoColor=ffb000)

</div>

```text
~$ ./there-is-escape
  [ BASLA ]  [ AYARLAR ]

  choose:  demon   "kaçması gereken sen misin onlar mı"
           human   "sadece hayatta kalmaya çalışan bi insan (MI??)"
           spirit  "o kadar da kötü olmasa gerek !?"

  W A S D  move · click  shoot · survive = score
```

## 🎮 How to play
| key | action |
|---|---|
| `W` `A` `S` `D` | move |
| mouse click | shoot at that point |
| — | new enemies appear every few seconds; one touch and it's over |

Your score is **how many seconds you survive**.

## 🧱 Inside
```text
src/escape/
  IlkEkran.java        start screen (main)
  KarakterSecimi.java  character select: demon · human · spirit
  OyunEkrani.java      game loop: Swing timers, spawns, collisions, score
  AyarlarEkrani.java   settings: volume slider, soundtrack picker
  OyunMuzigi.java      background music (javax.sound)
src/resimler/          sprites and the menu gif
src/res/               put your own .wav soundtrack here (see below)
```

## 🚀 Run it
Open the folder in **NetBeans** and press Run. The UI uses NetBeans' AbsoluteLayout library, which NetBeans already includes.

### 🎵 Music
The original soundtrack wasn't added to the repo, because the songs are copyrighted and each file is around 40 MB. To get music, put `.wav` files into `src/res/` with these names: `sidewalkandskeleton.wav`, `sleepwalker.wav`, `hotlinebling.wav`, `Starset_Monster.wav`. If they're missing, the game just runs quietly.

<div align="center"><sub>part of <a href="https://github.com/hayrettinES">hayrettinOS</a> · first game, first escape</sub></div>
