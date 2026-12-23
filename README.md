![JAScripts HarvestingCreator](images/banner.png)

# JAScripts_HarvestingCreator

**Create harvesting zones in-game, without touching code.** Open the tablet, place your points, choose the rewards and save. The zone goes live for everyone instantly, with no restart.

Works with **QBOX, QBCore and ESX** (detected automatically).

### 🛒 [Buy on our store](https://ja-scripts.tebex.store/) | 💬 [Join our Discord](https://discord.gg/R46vCsgE3b)

> This repository is a showcase. It does not contain the script. The resource is sold on our Tebex store and protected by Cfx.re Asset Escrow.

## 📱 Admin tablet
- Create, edit, duplicate and delete as many zones as you need
- Place points by hand with a live prop preview, or generate them around you
- Full blip editor: icon, colour, size and area
- Ready-made templates, player statistics and estimated yield per hour
- Separate ACE permissions to view, edit, delete and teleport

| Points and prop | Blip editor |
|---|---|
| ![Points and prop](images/02_points_and_prop.png) | ![Blip editor](images/03_blip.png) |
| **Rewards** | **Requirements** |
| ![Rewards](images/04_rewards.png) | ![Requirements](images/05_requirements.png) |
| **Illegal zones** | **Statistics** |
| ![Illegal zones](images/06_illegal.png) | ![Statistics](images/08_statistics.png) |

*The zones, items and numbers in the images are examples.*

## ⛏️ Gameplay
- Points that run out for everyone and respawn
- Multiple rewards with their own chances, including rare items
- Levels and XP, required tools that can break, and an optional minigame
- Processing: turn materials into other items
- Group bonus and high season events
- Job or gang restrictions, opening hours and daily limits
- Illegal zones with minimum police on duty and police alerts

## 📋 Discord logs
Four separate webhooks: harvests, rare items, admin actions and suspicious attempts.

## 🔒 Security
- Rewards are decided and delivered only by the server
- No client event gives items, and reward chances are never sent to players
- Bait events detect and kick anyone trying to trigger fake rewards

## ⚙️ Customisation
- Two open config files: keys, notifications, progress bar, markers, limits, levels, police and more
- Change the tablet title, logo and colours
- English, Portuguese and French included

## 📦 Requirements
- [ox_lib](https://github.com/overextended/ox_lib)
- [oxmysql](https://github.com/overextended/oxmysql)
- OneSync
- ox_inventory (required on QBOX, optional on QBCore and ESX)
- ox_target (optional)
- FXServer build 5181 or newer

---

© JA Scripts. All rights reserved.
