file name: **ff2_vsh2defaults.ff2**

**rage_cbs_bowrage**:
| Argument name                    | Default Value                   | Description                        |
| :---                             |     :---:                       |          :---                      |
| attributes                       | "6 ; 0.5 ; 37 ; 0.0 ; 280 ; 19" | Weapon's attributes                |
| max                              | "9"                             | Weapon's max ammo                  |
| ammo                             | "1"                             | Weapon's ammo                      |
| clip                             | "1"                             | Weapon's clip                      |
| classname                        | "tf_weapon_compound_bow"        | Weapon's classname                 |
| index                            | "1005"                          | Weapon's item def index            |
| level                            | "101"                           | Weapon's level                     |
| quality                          | "5"                             | Weapon's quality                   |
| force switch                     | "1"                             | If true, set this as active weapon |


**rage_cloneattack**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |
| health                    | ""                              | Minion health formula                                           |
| attributes                | ""                              | Weapon's max ammo                                               |
| ammo                      | "-1"                            | Minion's ammo                                                   |
| clip                      | "-1"                            | Minion's clip                                                   |
| class                     | ""                              | Weapon's classname                                              |
| weapon mode               | "0"                             | if true, minion will be using weapon                            |
| classname                 | ""                              | Weapon's classname                                              |
| index                     | "191"                           | Weapon's item def index                                         |
| custom model              | "1"                             | If false, use boss' model                                       |
| model                     | ""                              | Model path, Should be precached                                 |
| ratio                     | "0.0"                           | [0, 1.0] If 0, spawn all dead people, else it's 'dead * ratio'  |
| slay on death             | "1"                             | If true, minion will be slain when the owner dies               |

//TODO