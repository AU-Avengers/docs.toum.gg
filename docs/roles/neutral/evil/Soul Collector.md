---
title: Soul Collector
description: Collect souls to become Death!
custom_edit_url: null
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<img src={useBaseUrl('/img/Icons/SoulCollector.png')} align="left" style={{ height: 65, marginRight: '12px' }} />

# Soul Collector

### _Collect Souls To Become Death!_

#### **Alignment:** Neutral Evil

The **Soul Collector** reaps players to eventually collect their souls and become [**Death**](/docs/roles/neutral/evil/death). Passive Souls (if enabled) are handed out with living players being reaped. Upon getting all the required souls, Death is announced and must survive the meeting to win.

### Abilities

|                                               Button                                               | Ability  |               Description                |           Type            |
| :------------------------------------------------------------------------------------------------: | :------: | :--------------------------------------: | :-----------------------: |
|    <img src={useBaseUrl('/img/NeutButtons/ReapButton.png')} alt="Button" style={{width: 50}} />    | **Reap** |        Reap multiple players close to you to retrieve their souls later. If a certain amount of reaped players are alive, a passive soul is granted.        |    Player Interaction     |
|    <img src={useBaseUrl('/img/NeutButtons/CollectButton.png')} alt="Button" style={{width: 50}} />    | **Collect** |        Collect the soul from a dead body if they were previously reaped. |    Player Interaction     |
| <img src={useBaseUrl('/img/NeutButtons/ReaperVentButton.png')} alt="Button" style={{width: 50}} /> | **Vent** | If enabled, the Soul Collector can vent. | Basic Ability (if enabled) |

### All Achievements
<details>
<summary>Main Achievements</summary>

<table>
  <thead>
    <tr class="centered-txt">
      <th>Icon</th>
      <th>Achievement</th>
    </tr>
  </thead>
  <tbody>
    <tr class="ach-rare">
      <td>
        <img src={useBaseUrl('/img/Achievements/DeathWish.png')} alt="Death Wish" style={{width:100}} />
      </td>
      <td><strong>Death Wish</strong><p>Reap at least 3 players at once in the first round.</p></td>
    </tr>
    <tr class="ach-rare">
      <td>
        <img src={useBaseUrl('/img/Achievements/DeathWish.png')} alt="Early Harvest" style={{width:100}} />
      </td>
      <td><strong>Early Harvest</strong><p>Reap all players at once before or on round 3.</p></td>
    </tr>
    <tr class="ach-epic">
      <td>
        <img src={useBaseUrl('/img/Achievements/Gravedigger.png')} alt="Gravedigger" style={{width:100}} />
      </td>
      <td><strong>Gravedigger</strong><p>Manually collect at least 2 souls in a single round.</p></td>
    </tr>
  </tbody>
</table>

</details>

<details>
<summary>Hidden Achievements</summary>

<table class="centered-txt">
  <thead>
    <tr>
      <th>Icon</th>
      <th>Achievement</th>
    </tr>
  </thead>
  <tbody>
    <tr class="ach-legendary">
      <td>
        <img src={useBaseUrl('/img/Achievements/TheFinalCountdown.png')} alt="The Final Countdown" style={{width:100}} />
      </td>
      <td><strong>The Final Countdown</strong><p>Win as Death within 3 rounds.</p></td>
    </tr>
  </tbody>
</table>

</details>

### Options

| Option                  | Description                                     |  Type   | Default |    Range     |
| ----------------------- | ----------------------------------------------- | :-----: | :-----: | :----------: |
| Reap Cooldown           | Cooldown for using the Infect ability.          | Seconds |   25s   |   10 - 60s   |
| Reap Uses per Round | How many times the Reap ability can be used per round. | Count | 5 | 1 - 30 / ∞ |
| Reap Radius | The radius the Reap ability will collect within. | Units | 0.30 unit(s) | 0.05 - 1.00 units |
| Living Reaps to Gain Passive Soul | The number of living reaps needed to gain a passive soul. | Count | 3 | 0 - 10 |
| Souls Needed to Win | How many souls are needed to become Death. | Count | 6 | 3 - 10 |
| Collect Cooldown | The time between being able to collect souls. | Seconds | 5s | 5 - 120s |
| Collect Uses per Round | How many times souls can be collected per round. | Count | 5 | 1 - 30 / ∞ |
| After Win | Determines the outcome of the Soul Collector winning. | String | Ends Game | Ends Game / Condemns Player / Nothing |
| ┗ Hide Role on Win Notification | Determines if the Soul Collector's role is hidden when their win is announced. | Toggle | False | True / False |
| Can Vent | Determines whether the Soul Collector can vent. | Toggle  |  False  | True / False |
| Has Impostor Vision | Determines if the Soul Collector has Impostor Vision. | Toggle | True | True / False |
