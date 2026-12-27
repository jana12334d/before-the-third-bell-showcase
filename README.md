# Before the Third Bell · قبل الرنّة الثالثة

**Jeddah, 1998** · Arabic first-person survival horror by Jana Mufti  
`Godot 4.8` `GDScript` `PC` · Development build 0.3

[![The Listener in the hotel’s projection room](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/listener.jpg)](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/)

**[Watch the in-engine preview · 6 seconds](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/)** &nbsp; / &nbsp; [استكشفي الفندق بالعربي](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/?lang=ar) &nbsp; / &nbsp; [Direct MP4](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/media/preview.mp4)

Reem enters a seaside hotel looking for her sister. At reception she finds her own body. The watch on its wrist is two hours ahead.

## One door, two perspectives

There are two knocks on the kitchen door. Lock it and Reem can escape. In the next chapter, you play as Sahar, the sister who was knocking.

![Reem leaves the locked kitchen door behind. Sahar must find a way out from the other side.](docs/kitchen.svg)

**What carries over?** The decision changes Sahar’s first encounter and how many flares she has left. The player discovers the cost by taking control of the person who paid it.

## Building the hotel

| System | Design |
| --- | --- |
| Layout | A floor plan for each wing drives both the 3D geometry and the grid enemies use to navigate. Across 12 chapters, 117 corridors connect 108 rooms. |
| Pursuit | Four enemies respond differently to light, sound and movement. Divert a call to another room to distract the Listener. Run and your footsteps can draw it back. |
| Story state | Evidence and decisions persist across three playable perspectives. A separate investigation changes a closing scene. |

## Six rooms in the hotel

| Reception | The records office |
| --- | --- |
| [![Blue windows and brass lamps at the front desk](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/reception.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/reception.jpg) | [![Hotel records](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/archive.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/archive.jpg) |
| **The laundry** | **The rooftop pool** |
| [![A sheet hangs between the washing machines](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/laundry.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/laundry.jpg) | [![The pool above the hotel](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/pool.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/pool.jpg) |
| **The greenhouse** | **The wharf** |
| [![Plants behind green glass](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/garden.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/garden.jpg) | [![An overturned boat inside the hotel](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/wharf.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/before-the-third-bell/media/wharf.jpg) |

<details>
<summary><b>Testing the chapter transition</b></summary>

Automated runs cover connectivity, checkpoint recovery, timed interactions and routes to the three main endings. Human playtesting for pacing and difficulty is pending.

A useful manual check is to replay the kitchen scene twice with the same starting inventory. Change only the door decision, then compare Sahar’s first encounter and flare count. Reload each checkpoint and check whether both outcomes persist.

</details>

<div dir="rtl" lang="ar">

## قبل الرنّة الثالثة

جدّة، ١٩٩٨. تدخل ريم فندقًا على البحر بحثًا عن أختها. عند الاستقبال تلاقي جثّتها، والساعة على معصمها تسبقها بساعتين.

تسمعين دقّتين من خلف باب المطبخ. لو أقفلتيه، ريم تقدر تهرب. في الفصل اللي بعده تلعبين بسحر، أختها اللي كانت تدقّ الباب. القرار اللي أنقذ ريم يغيّر طريق هروب سحر وكم شعلة تبقّى لها.

[شاهدي المقطع واستكشفي ستة مواقع من الفندق](https://jana12334d.github.io/jana123345d.github.io/projects/before-the-third-bell/?lang=ar)

</div>

---

**Capture notes** · Staged Godot camera shots with sound effects. Contains horror imagery and changing light. Source files, production assets and playable builds remain private.

[More projects by Jana Mufti](https://github.com/jana12334d) · [Who Is Breathing?](https://github.com/jana12334d/who-is-breathing-showcase)
