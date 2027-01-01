# World Armies جيوش العالم

A free fan-made mod for Command & Conquer Generals: Zero Hour. Fourteen real armies, each with its own vehicles, superweapon, voices and campaign. [بالعربية](#بالعربية)

![A column of Jordanian M60 Phoenix tanks crossing the desert](docs/jordan-column.webp)

**[Download World Armies 9.0](https://github.com/alaa-talab/world-armies/releases/latest)** (public beta, free). You need your own copy of Generals and Zero Hour.

Every picture on this page is from the running game or its launcher.

## Install

1. Open the [download page](https://github.com/alaa-talab/world-armies/releases/latest) and download `WorldArmies-9.0-Setup.exe` (1.5 GB).
2. Start it.
3. Start World Armies from your desktop and press PLAY. The launcher finds your Zero Hour (Steam, EA App or CD) and connects its files. Your own game is only read and stays as it is.

Windows 10 or 11, 64 bit. World Armies needs about 5 GB of free space, and the download another 1.5 GB. This is a beta: please report faults under [Issues](https://github.com/alaa-talab/world-armies/issues).

## What is in it

- **14 armies** with their own tanks, jets, ships, soldiers and buildings. The units speak their own language.
- **42 battles** from real wars, three for each army, from Gallipoli in 1915 to Mali in 2013.
- **14 superweapons**, one per army, each modelled on a real weapon.
- **19 skirmish maps** of real places, five of them at sea.
- Its own launcher and menu, and the anthem of every nation.

## Jets that land on a moving carrier

The original engine cannot land an aircraft on a ship that is sailing. This version of it can. A jet leaves by catapult, fights, comes back, is caught by the wire, folds its wings and rolls to its place while the carrier keeps moving.

<img src="docs/landing.webp" width="100%" alt="A jet lands on the deck of a sailing carrier and is stopped by the wire">

## The armies

![One machine from each of the fourteen armies](docs/armies.webp)

| Army | Superweapon | Battles |
| --- | --- | --- |
| Jordan | HIMARS Storm | Karameh 1968, Latrun 1948, Tel Maschara 1973 |
| Egypt | Scud Brigade Barrage | The Crossing 1973, Suez 1973, Kabrit 1973 |
| Saudi Arabia | DF-21 Strike | Khafji 1991, The Coast Road 1991, Al-Wadiah 1969 |
| Israel | Jericho III | Valley of Tears 1973, The Chinese Farm 1973, Ammunition Hill 1967 |
| United States | B-21 Deep Strike | 73 Easting 1991, Bastogne 1944, Ia Drang 1965 |
| Russia | RS-28 Sarmat | Prokhorovka 1943, Kalach 1942, Seelow Heights 1945 |
| China | DF-41 | Shangganling 1952, Taierzhuang 1938, Pingxingguan 1937 |
| India | Agni-V | Longewala 1971, Tololing 1999, Zoji La 1948 |
| United Kingdom | Trident II | Goose Green 1982, Snipe 1942, Pegasus Bridge 1944 |
| France | ASMPA-R Strike | Bir Hakeim 1942, Ametettai 2013, Strasbourg 1944 |
| Turkey | Tayfun Barrage | Ariburnu 1915, The Great Offensive 1922, Kut 1916 |
| South Korea | Hyunmoo-5 | Incheon 1950, Dabu-dong 1950, Chuncheon 1950 |
| Iran | True Promise | Abadan 1981, Khorramshahr 1982, al-Faw 1986 |
| North Korea | Hwasong-18 | Seoul 1950, Daejeon 1950, The Naktong Bulge 1950 |

![Tanks firing at each other in the desert](docs/battle.webp)

## How it is made

- **Build.** About 46,000 lines of Python write the units, weapons, maps and battles and pack them for the game.
- **Vehicles.** Many start as a free 3D model by another maker, are cut into hull, turret, gun and wheels, and are rebuilt for the game. Jordan's M60 went from 117,000 triangles to 12,000. The rest are drawn for this mod.
- **Engine.** Built on [GeneralsGameCode](https://github.com/TheSuperHackers/GeneralsGameCode) by TheSuperHackers, who look after the source code EA released under the GPL. The carrier landings and other changes touch 31 of its files. The changed source code is on the download page (`WorldArmies-9.0-source.zip`, GPL 3).
- **Voices.** All of them are made by a computer. AI tools helped to build this mod.
- **Tests.** A test run plays all 42 battles by itself in about three minutes.

![The World Armies launcher](docs/launcher.webp)

## Credits

Created by **Alaa Talab** · [Astrovate](https://astrovate.space) · [astrovate.space/alaa](https://astrovate.space/alaa)

The 3D models come from many makers who share their work for free. All of them are named in [CREDITS.md](CREDITS.md).

EA has not endorsed and does not support this product. Command & Conquer Generals: Zero Hour is a trademark of Electronic Arts. This is a free fan project and it is not for sale. No game files are in this repository.

## بالعربية

<div dir="rtl">

جيوش العالم مود مجاني من صنع لاعب للعبة جنرالز زيرو أور: ١٤ جيشًا حقيقيًا، لكل جيش آلياته وسلاحه الخارق وأصواته وحملته الخاصة.

- **١٤ جيشًا**: الأردن ومصر والسعودية وإسرائيل وأمريكا وروسيا والصين والهند وبريطانيا وفرنسا وتركيا وكوريا الجنوبية وإيران وكوريا الشمالية.
- **٤٢ معركة** من حروب حقيقية، ثلاث لكل جيش، من غاليبولي ١٩١٥ إلى مالي ٢٠١٣. من بينها الكرامة والعبور والخفجي.
- **١٩ خريطة** لأماكن حقيقية، خمس منها في البحر.
- **هبوط حقيقي على حاملة الطائرات**: الطائرة تقلع وتقاتل وتعود وتهبط على السفينة وهي تتحرك.

**[تحميل جيوش العالم ٩.٠](https://github.com/alaa-talab/world-armies/releases/latest)** (نسخة تجريبية مجانية). تحتاج نسختك الأصلية من جنرالز وزيرو أور. حمّل الملف `WorldArmies-9.0-Setup.exe` وشغّله.

شركة EA لا تدعم هذا المود ولم توافق عليه رسميًا. هذا مشروع مجاني من محبي اللعبة وليس للبيع.

</div>
