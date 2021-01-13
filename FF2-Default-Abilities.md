file name: **ff2_vsh2defaults.ff2**

### GENERIC:
# **rage_cbs_bowrage**:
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


# **rage_cloneattack**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |
| health                    | ""                              | Minion health formula                                           |
| attributes                | ""                              | Weapon's attributes                                             |
| ammo                      | "-1"                            | Minion's ammo                                                   |
| clip                      | "-1"                            | Minion's clip                                                   |
| class                     | ""                              | Minion's classname                                              |
| weapon mode               | "0"                             | if true, minion will be using weapon                            |
| classname                 | ""                              | Weapon's classname                                              |
| index                     | "191"                           | Weapon's item def index                                         |
| custom model              | "1"                             | If false, use boss' model                                       |
| model                     | ""                              | Model path, Should be precached                                 |
| ratio                     | "0.0"                           | [0, 1.0] If 0, spawn all dead people, else it's 'dead * ratio'  |
| slay on death             | "1"                             | If true, minion will be slain when the owner dies               |


# **rage_explosive_dance**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |
| count                     | "35"                            | number of explosions                                            |
| damage                    | "180.0"                         | explosion damage                                                |
| distance                  | "350.0"                         | explosion distance                                              |
| taunt                     | "1 "                            | if true, force boss to taunt                                    |
| delay                     | "0.12"                          | explosion delay                                                 |
| sound                     | ""                             | if true, minion will be using weapon                             |


# **rage_instant_teleport**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |
| stun                      | "2.0"                           | stun duration                                                   |
| slowdown                  | "0.0"                           | stun slowdown                                                   |
| sound                     | "1"                             | if true, play stun sound                                        |
| particle                  | ""                              | particle effect to dispatch                                     |
| flags                     | ""                              | hexadecimal flag for stun                                       |


# **rage_tradespam**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |



# **rage_matrix_attack**:
| Argument name             | Default Value                   | Description                                               |
| :---                      |     :---:                       |          :---                                             |
| timescale                 | "0.5"                           | new host_timescale value                                  |
| duration                  | "1.0"                           | matrix attack duration                                    |
| delay                     | "0.2"                           | next attack delay                                         |
| particle                  | ""                              | particle effect to dispatch                               |
| flags                     | ""                              | hexadecimal flag for stun                                 |


# **rage_new_weapon**:
| Argument name             | Default Value                   | Description                                               |
| :---                      |     :---:                       |          :---                                             |
| weapon slot               | "-1"                            | weapon slot to strip                                      |
| attributes                | ""                              | Weapon's attributes                                       |
| classname                 | ""                              | Weapon's classname                                        |
| index                     | "-1"                            | Weapon's item def index                                   |
| level                     | "39"                            | Weapon's level                                            |
| quality                   | "5"                             | Weapon's quality                                          |
| ammo                      | "5"                             | Weapon's ammo                                             |
| clip                      | "7"                             | Weapon's clip                                             |
| force switch              | "1"                             | if true, force player to use new weapon                   |


# **rage_overlay**:
| Argument name             | Default Value                   | Description                                               |
| :---                      |     :---:                       |          :---                                             |
| path                      | ""                              | overlay model path                                        |
| duration                  | "6.0"                           | overlay duration                                          |


# **rage_stun**:
| Argument name             | Default Value                   | Description                                    |
| :---                      |     :---:                       |          :---                                  |
| delay                     | "0.0"                           | weapon slot to strip                           |
| duration                  | "5.0"                           | stun duration                                  |
| distance                  | "0.0"                           | stun distance                                  |
| flags                     | ""                              | hexadecimal stun flag                          |
| slowdown                  | "0.0"                           | stun slow down                                 |
| sound                     | ""                              | sound to play                                  |
| particle                  | "yikes_fx"                      | weapon's ammo                                  |
| uber                      | "1"                             | Ignore ubered players                          |
| friendly                  | ConVar(mp_friendlyfire)         | if true, stun players on same team             |
| basejumper                | ConVar(ff2_base_jumper_stun)    | if true, removes base jumper                   |
| max                       | "6.0"                           | max stun duration                              |
| add                       | "0.0"                           | stun duration to add for each player stunned   |
| solo                      | "0.0"                           | stun duration if it was solo rage              |


# **rage_stunsg**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| duration                  | "7.0"                           | stun duration                                                             |
| distance                  | "0.0"                           | stun distance                                                             |
| health                    | ""                              | building health formula (m_iMaxHealth * health)                           |
| ammo                      | "0.0"                           | stun slow down                                                            |
| rocket                    | ""                              | sound to play                                                             |
| particle                  | "yikes_fx"                      | weapon's ammo                                                             |
| building                  | "1"                             | bitflag for building type, (1 = sentry, 10 = dispenser, 100 = teleporter) |
| friendly                  | ConVar(mp_friendlyfire)         | if true, stun players on same team                                        |


# **rage_uber**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| duration                  | "5.0"                           | uber duration                                                             |


# **special_democharge**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| delay                     | "0.0"                           | charge delay                                                              |
| rage                      | "2.0"                           | rage to remove each charge                                                |
| cooldown                  | "0.0"                           | charge cooldown                                                           |
| minimum                   | "10.0"                          | min rage to charge                                                        |
| maximum                   | "100.0"                         | max rage to charge                                                        |
| duration                  | "0.25"                          | charge duration                                                           |

### SPECIALS:
# **model_projectile_replace**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| projectile                | ""                              | projectile classname                                                      |
| model                     | ""                              | model path name                                                           |

# **spawn_many_objects_on_death**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| classname                 | ""                              | entity classname                                                          |
| model                     | ""                              | model path name                                                           |
| skin                      | "0"                             | entity skin                                                               |
| amount                    | "14"                            | number of entities to spawn                                               |
| distance                  | "30.0"                          | spawn altitude                                                            |

# **special_cbs_multimelee**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |
| attributes                | "68 ; 2 ; 2 ; 3.1 ; 275 ; 1"    | melee's attributes                                                        |

# **special_dissolve**:
| Argument name             | Default Value                   | Description                                                               |
| :---                      |     :---:                       |          :---                                                             |

# **special_dropprop**:
| Argument name             | Default Value                   | Description                                                     |
| :---                      |     :---:                       |          :---                                                   |
| model                     | ""                              | model path name                                                 |
| remove ragdolls           | "0"                             | if true, removes ragdoll                                        |
| duration                  | "0.0"                           | entity life-time                                                |

# **special_noanims**:
| Argument name             | Default Value                   | Description                                                   |
| :---                      |     :---:                       |          :---                                                 |
| custom model animation    | "0"                             | entity life-time                                              |
| custom model rotates      | "0.0"                           | spawn altitude                                                |
