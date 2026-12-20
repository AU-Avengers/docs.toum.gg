---
title: Altruist
description: Revive dead Crewmates!
custom_edit_url: null
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<img src={useBaseUrl('/img/Icons/Altruist.png')} align="left" style={{ height: 65, marginRight: '12px' }} />

# Altruist

<div className="role-header">
  <img
    className="role-banner"
    src={useBaseUrl('/img/RoleBanners/AltruistBanner.png')} />

  <div className="role-info">
    <div className="role-tagline">
      Revive Dead Crewmates!
    </div>

  <div className="role-alignment">
      <b>&#8226; Alignment:</b> Crewmate Protective
    </div>

<p>
      The **Altruist** can **revive** dead players in one of three possible ways. However, killers will be alerted and know the locations of revived players and the Altruist!
</p>

  </div>
</div>

:::important[Strategy Guide]

All Killers are alerted to a revive attempt — watch out for players that move towards the Altruist/revived, as it may indicate that they're an evildoer!

:::

---

## Abilities

|                                             Button                                             |  Ability   |               Description               |        Type        |
| :--------------------------------------------------------------------------------------------: | :--------: | :-------------------------------------: | :----------------: |
| <img src={useBaseUrl('/img/CrewButtons/ReviveButton.png')} alt="Button" style={{width: 50}} /> | **Revive** | Revive a group of dead bodies near you. | Player Interaction |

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
    <tr class="ach-epic">
      <td>
        <img src={useBaseUrl('/img/CrewButtons/ReviveButton.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>Mass Resurrection</strong><p>Revive 2 or more players with a single Revive.</p></td>
    </tr>
    <tr>
      <td>
        <img src={useBaseUrl('/img/CrewButtons/ReviveButton.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>Lost Cause</strong><p>Revive a player, only for them to die again.</p></td>
    </tr>
  </tbody>
</table>

</details>

## Options

|   Option    |                           Description                           |  Type  |     Default     |                   Range                    |
| :---------: | :-------------------------------------------------------------: | :----: | :-------------: | :----------------------------------------: |
| Revive Type | Determines which type of Revive ability the Altruist will have. | String | Group Sacrifice | Group Sacrifice / Group Revive / Sacrifice |

### Group Sacrifice / Revive Options

- **Group Sacrifice:** The Altruist will sacrifice themselves to revive multiple dead players within the set radius, and the Altruist's body will be removed when successful.
- **Group Revive:** The Altruist can revive multiple dead players within the set radius, a set number of times.

| Option                             | Description                                                                    |    Type    |        Default         |                         Range                          |
| ---------------------------------- | ------------------------------------------------------------------------------ | :--------: | :--------------------: | :----------------------------------------------------: |
| Revive Range                       | The radius for reviving players.                                               | Multiplier |         0.25x          |                         1 - 5                          |
| Revive Duration                    | How long it takes to revive dead players.                                      |  Seconds   |           5s           |                        1 - 15s                         |
| Revive Uses (Group Revive)         | How many times the Altruist can use their ability.                             |   Count    |           2            |                         1 - 5                          |
| Freeze Altruist During Revive      | Determines whether the Altruist will be frozen when attempting to revive.      |   Toggle   |          True          |                      True / False                      |
| Hide Bodies at Beginning of Revive | Determines whether bodies will disappear at the beginning of a revive attempt. |   Toggle   |         False          |                      True / False                      |
| Killers Alerted Before Revive      | Determines whether killers will be alerted that a revive is happening.         |   String   |         Nobody         | Nobody / Neutrals / Impostors / Neutrals and Impostors |
| Kilers Alerted After Revive        | Determines whether killers will be alerted after a successful revive.          |   String   | Neutrals and Impostors | Nobody / Neutrals / Impostors / Neutrals and Impostors |

### Sacrifice Options

- **Sacrifice:** The Altruist will sacrifice themselves to revive a dead player, and their body will be removed if the revive is successful.

| Option                             | Description                                                                    |  Type   |        Default         |                         Range                          |
| ---------------------------------- | ------------------------------------------------------------------------------ | :-----: | :--------------------: | :----------------------------------------------------: |
| Revive Duration                    | How long it takes to revive dead players.                                      | Seconds |           5s           |                        1 - 15s                         |
| Revive Uses                        | How many times the Altruist can use their ability.                             |  Count  |           2            |                         1 - 5                          |
| Freeze Altruist During Revive      | Determines whether the Altruist will be frozen when attempting to revive.      | Toggle  |          True          |                      True / False                      |
| Hide Bodies at Beginning of Revive | Determines whether bodies will disappear at the beginning of a revive attempt. | Toggle  |         False          |                      True / False                      |
| Killers Alerted Before Revive      | Determines whether killers will be alerted that a revive is happening.         | String  |         Nobody         | Nobody / Neutrals / Impostors / Neutrals and Impostors |
| Kilers Alerted After Revive        | Determines whether killers will be alerted after a successful revive.          | String  | Neutrals and Impsotors | Nobody / Neutrals / Impostors / Neutrals and Impostors |
