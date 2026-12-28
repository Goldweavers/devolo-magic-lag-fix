🌍 [Deutsch](guide-de.md) ∙ **English** ∙ [Français](guide-fr.md) ∙ [Home](../README.md)

# Fix lag spikes on devolo Magic powerline adapters

This guide shows how to find out whether your powerline adapters cause your lag spikes, and how to fix it by turning off their power saving mode.

> [!TIP]
> **In a hurry?** Open the web page of **each** adapter, go to **System > Management**, clear **Power saving enabled**, and save. Details in [Step 2](#step-2-turn-off-power-saving-mode).

- [Is this guide for you?](#is-this-guide-for-you)
- [Affected models](#affected-models)
- [Why it happens](#why-it-happens)
- [Step 1: Measure before changing anything](#step-1-measure-before-changing-anything)
- [Step 2: Turn off power saving mode](#step-2-turn-off-power-saving-mode)
- [Step 3: Measure again](#step-3-measure-again)
- [Our results](#our-results)
- [Still lagging?](#still-lagging)
- [What did not help](#what-did-not-help)
- [Undo the change](#undo-the-change)
- [FAQ](#faq)
- [Sources](#sources)

## Is this guide for you?

Yes, if:

- your PC or console reaches the router through devolo Magic powerline adapters;
- your game freezes or shows a lag icon for a split second, again and again;
- your download speed is fine.

We tested it on this setup:

| Location | Adapter | Firmware |
|---|---|---|
| Router side | devolo Magic 1 LAN 1-1 | 7.12.9.142 |
| PC side | devolo Magic 1 WiFi 2-1 | 6.0.1 |

The game was Overwatch, on Windows 10 with a fiber connection.

## Affected models

The manuals of these models describe the same setting, and almost all of them warn that latency may suffer. We only took measurements on two models.

| Model | Status | Power saving out of the box, per the manual |
|---|---|---|
| Magic 1 LAN 1-1 | ✅ Tested | [2018](https://www.avxperten.dk/files/179523/mmo_62343043_1542640444_7673_1294.pdf): **on**<br>[later edition](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f): **off** |
| Magic 1 WiFi 2-1 | ✅ Tested | [2018](https://www.avxperten.dk/files/179519/mmo_62343046_1542618984_1914_27473.pdf): unclear¹<br>[2021](https://gzhls.at/blob/ldb/1/4/d/b/00d99cffc8207f0d111ad56a334b22cdbdc8.pdf): **off** |
| Magic 1 WiFi mini | 📖 Per the manual | [manual](https://m.media-amazon.com/images/I/B1kAgo6H3qS.pdf): **off** |
| Magic 2 LAN 1-1 | 📖 Per the manual | [2018](https://asset.conrad.com/media10/add/160267/c1/-/de/001826344ML01/bedienungsanleitung-1826344-devolo-magic-2-lan-powerline-erweiterungsadapter-8255-ch-powerline-2400-mbits.pdf): **on**<br>[current edition](https://www.devolo.de/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf): **off** |
| Magic 2 LAN triple | 📖 Per the manual | [manual](https://asset.conrad.com/media10/add/160267/c1/-/en/002150839ML00/upute-za-rukovanje-2150839-devolo-magic-2-lan-triple-starter-kit-powerline-pocetni-komplet-8517-eu-powerline-2400-mbits.pdf): **off** |
| Magic 2 LAN DINrail | 📖 Per the manual | [manual](https://gzhls.at/blob/ldb/6/5/c/2/4c34171483691f74e40ce8256bcd869835ec.pdf): **off** |
| Magic 2 WiFi next | 📖 Per the manual | [manual](https://www.devolo.pl/media/30/b3/76/1753864182/Manual_devolo_Magic_2_WiFi_next_DE_EN_FR_NL.pdf): **off** |
| Magic 2 WiFi 6 next | 📖 Per the manual | [manual](https://www.devolo.de/media/fa/30/62/1779284429/devolo_Magic_2_WiFi_6_next_DE_EN_ES_FR_NL.pdf): **off** |
| Magic 2 WiFi 2-1 | 📖 Per the manual | [2018](https://images-eu.ssl-images-amazon.com/images/I/A1yG6-hfvDS.pdf): unclear¹<br>2021: **off** |

<sub>¹ The 2018 WiFi manuals use “PowerSave” for standby, so they do not settle the question.</sub>

Do not rely on the factory setting: power saving was on for both of our adapters. **Always check yours**, even on a Magic 2. Do you own a model we have not tested? [Share your results](../../../issues).

## Why it happens

```mermaid
flowchart LR
    PC[PC] -- Ethernet --> A[Adapter<br>PC side]
    A -- "Electrical wiring<br>⚠️ delay appears here" --> B[Adapter<br>router side]
    B -- Ethernet --> R[Router]
    R --> I((Internet))
```

Power saving mode starts when little data goes through the adapter. devolo's own settings page warns that latency may suffer.

An online game sends small packets, dozens of times per second. That is very little data, so the adapter can enter power saving mode **while you are playing**. Packets are not lost, they arrive late.

A speed test sends a lot of data, so it probably never triggers this mode. That is why your speed can look perfect while your game stutters.

## Step 1: Measure before changing anything

1. Find your router's address. It is often `192.168.1.1`. On Windows, run `ipconfig` and look for **Default Gateway**.
2. Close your downloads, then ping the router 100 times.

   Windows:
   ```powershell
   ping -n 100 192.168.1.1
   ```
   macOS or Linux:
   ```bash
   ping -c 100 192.168.1.1
   ```
3. Write down the **average** and the **maximum**.

If the maximum is far above the average, something between your PC and your router adds delay. If the results are low and steady, your adapters are probably not the problem: go to [Still lagging?](#still-lagging)

## Step 2: Turn off power saving mode

> [!IMPORTANT]
> Do this on **every** adapter, not only the one next to your PC.

1. Find the address of each adapter in the list of connected devices on your router. The free **devolo Home Network** app and the **devolo Cockpit** software can also open the adapter's page.
2. Open that address in your browser, for example `http://192.168.1.10`.
3. Go to **System > Management**.
4. Clear **Power saving enabled**. On some models, the checkbox is called **Enable**, under the heading **Powersave mode**.
5. Click the green **save** button (floppy disk icon).
6. Reload the page and check that the box is still clear.
7. Repeat on the other adapters.

> [!CAUTION]
> On the **Powerline** page, do not click **Leave Powerline network**. It would unpair the adapter and cut your connection.

You can leave **Standby** on. It only starts when no powered-on device is connected to the adapter.

## Step 3: Measure again

Run the same command as in [Step 1](#step-1-measure-before-changing-anything) and compare. The maximum should drop the most.

Then play a few games. That is the test that matters.

## Our results

Each column is a one-minute measurement on an idle PC, with 750 to 860 pings per target.

| | Before | Power saving off |
|---|---|---|
| Ping to the router, median | 5 ms | **1 ms** |
| Ping to the router, worst | 115 ms | **17 ms** |
| Ping to the Internet, median | 13 ms | **6 ms** |
| Ping to the Internet, worst | 119 ms | **20 ms** |
| Internet pings above 20 ms | 5.7% | **0%** |
| Lost pings | 0 | 0 |

> [!NOTE]
> These numbers come from one home, with the game closed. We have not yet recorded a full game session since the change.

## Still lagging?

Try these in order:

1. **Plug the adapters straight into the wall**, never into a power strip. A single outlet works better than one in a row of outlets.
2. **Plug your power strip into the adapter's built-in socket**, if it has one. Its filter reduces interference from power supplies. Stay within the power limit printed on the adapter.
3. **Check your processor.** On our PC, some freezes came from the processor reaching 100%. Limiting the frame rate in the game settings lowers the load.
4. **Try a long Ethernet cable** between the PC and the router for one evening. If the lag disappears, the powerline link is the cause.
5. **Keep the cable** if you can. It is the only option that removes powerline delay completely.

## What did not help

**Full power mode.** The **Powerline** page has a compatibility mode that lowers the signal to protect VDSL lines. We switched from automatic to **Full power**: the difference was too small to matter.

| | Power saving off | + Full power |
|---|---|---|
| Ping to the router, median | 1 ms | 2 ms |
| Ping to the router, worst | 17 ms | 14 ms |

If you or your neighbors use VDSL, keep the automatic mode.

**Buying new adapters.** We almost did. Check this setting first, it is free.

## Undo the change

Go back to **System > Management** on each adapter, check the power saving box again, and save.

## FAQ

**Will my electricity bill go up?**
Barely. The Magic 1 LAN manual lists 3.2 W at most.

**Is the setting on by default?**
It depends on the model and its age, see [Affected models](#affected-models). Check yours.

**Can the setting come back?**
Yes, after a factory reset. Holding the adapter's button for more than 10 seconds erases your settings.

**Does it work with other brands?**
We only tested devolo Magic 1. If your adapters have a power saving option, the same before-and-after test applies.

## Sources

- [devolo Magic 1 LAN manual](https://www.devolo.com/media/73/84/36/1753864013/Manual_devolo_Magic_1_LAN_DE_EN_FR_NL.pdf) (current edition, PDF)
- [devolo Magic 2 LAN manual](https://www.devolo.fr/media/ab/ba/ea/1753864023/Manual_devolo_Magic_2_LAN_DE_EN_FR_NL.pdf) (current edition, PDF)
- devolo Magic 1 LAN manual, version 1.0, September 2018: power saving and standby (p. 28), power outlets (p. 16 and 30)
- [Later edition of the Magic 1 LAN manual](https://manuals.plus/m/2632798a6e080abc1bd605b765d27009933d9c4baff962d655dcbccfb9fc1a7f), where power saving is off by default
