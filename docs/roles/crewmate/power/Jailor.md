---
title: Jailor
description: Jail and execute the evildoers!
custom_edit_url: null
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<img src={useBaseUrl('/img/Icons/Jailor.png')} align="left" style={{ height: 65, marginRight: '12px' }} />

# Jailor

<div className="role-header">
  <img
    className="role-banner"
    src={useBaseUrl('/img/RoleBanners/CrewmateBanner.png')} />

  <div className="role-info">
    <div className="role-tagline">
      Jail and execute the evils!
    </div>

  <div className="role-alignment">
      <b>&#8226; Alignment:</b> Crewmate Power<br />
    </div>

<p>
The **Jailor** can **jail** other players. During a meeting, everyone will see who is jailed. The Jailor can privately talk with the jailed player using the private chatbox. The Jailor can then decide whether to **execute** the jailed player (unless the Jailor is an **Imitator**). If the executed player is a Crewmate, the Jailor will lose the ability to Jail.
</p>

  </div>
</div>

:::important[Strategy Guide]

While the aim is to execute evildoers, sometimes it's a good idea to jail fellow Crewmates in order to learn more information or to protect them in meetings!

:::

---

### Abilities

|                                             Button                                              |   Ability   |         Description          |           Type           |
| :---------------------------------------------------------------------------------------------: | :---------: | :--------------------------: | :----------------------: |
|  <img src={useBaseUrl('/img/CrewButtons/JailButton.png')} alt="Button" style={{width: 50}} />   |  **Jail**   |        Jail a player.        |    Player Interaction    |
| <img src={useBaseUrl('/img/OtherButtons/ExecuteClean.png')} alt="Button" style={{width: 50}} /> | **Execute** | Execute the detained player. | Targeted Meeting Ability |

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
    <tr>
      <td>
        <img src={useBaseUrl('/img/CrewButtons/JailButton.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>No Chances</strong><p>Execute an Evil without talking to them.</p></td>
    </tr>
  </tbody>
</table>

</details>

<details>
<summary>Hidden Achievements</summary>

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
        <img src={useBaseUrl('/img/OtherButtons/ExecuteClean.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>To Kill a God</strong><p>Attempt to execute a Horseman or invulnerable player.</p></td>
    </tr>
  </tbody>
</table>

</details>

### Options

| Option                          | Description                                                               |  Type   | Default |    Range     |
| ------------------------------- | ------------------------------------------------------------------------- | :-----: | :-----: | :----------: |
| Jail Cooldown                   | Cooldown for being able to jail someone.                                  | Seconds |   20s   |   1 - 30s    |
| Max Number of Executes          | The maximum number of times the Jailor can successfully Execute.          |  Count  |    3    |    1 - 5     |
| Jail Same Person Twice In A Row | Determines whether the Jailor can Jail the same person twice in a row.    | Toggle  |  False  | True / False |
| Jailee Can Use Public Chat      | Determines whether the jailed player can use the public chat in meetings. | Toggle  |  False  | True / False |
