---
title: Seer
description: Reveal alliances to find evildoers!
custom_edit_url: null
---

import useBaseUrl from '@docusaurus/useBaseUrl';

<img src={useBaseUrl('/img/Icons/Seer.png')} align="left" style={{ height: 65, marginRight: '12px' }} />

# Seer

<div className="role-header">
  <img
    className="role-banner"
    src={useBaseUrl('/img/RoleBanners/SeerBanner.png')} />

  <div className="role-info">
    <div className="role-tagline">
      Reveal alliances to find evildoers!
    </div>

  <div className="role-alignment">
      <strong>&#8226; Alignment:</strong> Crewmate Investigative<br />
    </div>

<p>
 The **Seer** can compare the alignments of other players, learning if players are friendly or enemies by using their **Intuit** and **Gaze** abilities, or **Reveal** if comparing alignments only.
</p>

  </div>
</div>

:::important[Strategy Guide]

As the Seer, compare players who have given each other alibis to build a reliable network of information. Multiple comparisons over several rounds can quickly expose contradictions and hidden alliances.
:::

---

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
        <img src={useBaseUrl('/img/CrewButtons/SeerButton.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>Town of Hatred</strong><p>Find three unique pairs of enemies in a single game.</p></td>
    </tr>
    <tr class="ach-epic">
      <td>
        <img src={useBaseUrl('/img/CrewButtons/SeerButton.png')} alt="Icon" style={{width:100}} />
      </td>
      <td><strong>Role Twins</strong><p>Compare two non-Crewmates who share a role or alignment and find them to be friends.</p></td>
    </tr>
  </tbody>
</table>

</details>

### Role Settings

| Option                                         | Description                                                                   |  Type   | Default |    Range     |
| ---------------------------------------------- | ----------------------------------------------------------------------------- | :-----: | :-----: | :----------: |
| Compare Players Instead of Checking Alignments | Determines whether the Seer will compare or reveal alignments.                | Toggle  |  True   | True / False |
| Reveal / Compare Cooldown                      | Cooldown for using the Reveal ability                                         | Seconds |   20s   |   5 - 120s   |
| Max Uses of Reveal / Compare                   | Maximum number of times the Reveal / Compare ability can be used.             |  Count  |    5    |  1 - 15 / ∞  |
| Can Reveal/Compare More Than Once Per Round    | Determines whether the Seer can use their abilities more than once per round. | Toggle  |  False  | True / False |

### Compare Alignments Settings

| Option                                  | Description                                                |  Type  | Default |    Range     |
| --------------------------------------- | ---------------------------------------------------------- | :----: | :-----: | :----------: |
| ┣ Neutral Benigns Shows Friends to All  | Determines if Neutral Benign roles will show as friendly.  | Toggle |  False  | True / False |
| ┣ Neutral Evils Shows Friends to All    | Determines if Neutral Evil roles will show as friendly.    | Toggle |  False  | True / False |
| ┗ Neutral Outliers Shows Friends to All | Determines if Neutral Outlier roles will show as friendly. | Toggle |  False  | True / False |
| Can Only Compare Each Player Once       | Determines whether the Seer can only compare players once. | Toggle |  False  | True / False |

### Check (Reveal) Alignments Settings

| Option                           | Description                                                                |  Type  | Default |    Range     |
| -------------------------------- | -------------------------------------------------------------------------- | :----: | :-----: | :----------: |
| ┣ Crewmate Killing Roles are Red | Determines if the names of Crewmate Killing roles will show as red when revealed.        | Toggle |  False  | True / False |
| ┣ Neutral Benign Roles Are Red   | Determines if the names of Neutral Benign roles will show as red when revealed.        | Toggle |  False  | True / False |
| ┣ Neutral Evil Roles Are Red     | Determines if the names of Neutral Evil roles will show as red when revealed.        | Toggle |  False  | True / False |
| ┣ Neutral Killing Roles Are Red  | Determines if the names of Neutral Killing roles will show as red when revealed.        | Toggle |  True   | True / False |
| ┣ Neutral Outlier Roles Are Red  | Determines if the names of Neutral Outlier roles will show as red when revealed.        | Toggle |  False  | True / False |
| ┗ Traitor Swaps Colors           | Determines if the Traitor's name will turn red if they have been revealed. | Toggle |  True   | True / False |
