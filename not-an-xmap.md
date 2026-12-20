Follows pret/pokeplatinum naming conventions

## ARM9

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                                | Local Address |
|:-----------:|:----------:|--------------------------------------------|:-------------:|
| `02000000`  | -          | ARM9                                       | -             |
| `0201277C`  | `00000016` | IsNight                                    | `0x1277C`     |
| `020250C4`  | `00000064` | BerryPatches_Init                          | `0x250C4`     |
| `02025128`  | `0000005C` | BerryGrowthData_Init                       | `0x25128`     |
| `020251B0`  | `0000002C` | CalcMinutesRemainingInStage                | `0x251B0`     |
| `020251DC`  | `00000024` | CalcMoistureDrainRate                      | `0x251DC`     |
| `02025308`  | `0000006C` | AdvancePatchGrowth                         | `0x25308`     |
| `02025374`  | `0000006C` | DrainPatchMoisture                         | `0x25374`     |
| `020253E0`  | `000000A4` | BerryPatches_ElapseMinutes                 | `0x253E0`     |
| `02025D48`  | `00000024` | Underground_ConvertTreasureToBagItem       | `0x25D48`     |
| `02028A20`  | `000000B4` | Journal_CheckOpenOnContinue                | `0x28A20`     |
| `02042A98`  | `00000074` | ScrCmd_GetExchangeServiceCornerItemAndCost | `0x42A98`     |
| `02047FD0`  | `0000009C` | CalcTerrain                                | `0x47FD0`     |
| `0205EC84`  | `00000008` | SetFlag                                    | `0x5EC84`     |
| `0205EC8C`  | `00000008` | ClearFlag                                  | `0x5EC8C`     |
| `0205EC94`  | `00000008` | CheckFlag                                  | `0x5EC94`     |
| `0205EC9C`  | `00000036` | HandleFlag                                 | `0x5EC9C`     |
| `0205ECD4`  | `0000000C` | SystemFlag_SetBagAcquired                  | `0x5ECD4`     |
| `0205ECE0`  | `0000000C` | SystemFlag_CheckBagAcquired                | `0x5ECE0`     |
| `0205ECEC`  | `00000010` | CheckHearthomeGymLiftEnabled               | `0x5ECEC`     |
| `0205ECFC`  | `00000010` | SystemFlag_SetGameCompleted                | `0x5ECFC`     |
| `0205ED0C`  | `00000010` | SystemFlag_CheckGameCompleted              | `0x5ED0C`     |
| `0205ED1C`  | `00000010` | SystemFlag_SetHasPartner                   | `0x5ED1C`     |
| `0205ED2C`  | `00000010` | SystemFlag_ClearHasPartner                 | `0x5ED2C`     |
| `0205ED3C`  | `00000010` | SystemFlag_CheckHasPartner                 | `0x5ED3C`     |
| `0205ED4C`  | `00000010` | SystemFlag_SetStep                         | `0x5ED4C`     |
| `0205ED5C`  | `00000010` | SystemFlag_ClearStep                       | `0x5ED5C`     |
| `0205ED6C`  | `00000010` | SystemFlag_CheckStep                       | `0x5ED6C`     |
| `0205F264`  | `00000010` | SystemFlag_HandleStrengthActive            | `0x5F264`     |
| `0205F2D4`  | `00000010` | SystemFlag_HandleJournalAcquired           | `0x5F2D4`     |
| `020671BC`  | `00000078` | Pokemon_GetValue                           | `0x671BC`     |
| `02068AAC`  | `0000002C` | Pokemon_IsPersonalityShiny                 | `0x68AAC`     |
| `020690C4`  | `00000004` | Pokemon_GetStructSize                      | `0x690C4`     |
| `020690C8`  | `00000004` | BoxPokemon_GetStructSize                   | `0x690C8`     |
| `020690CC`  | `00000008` | Pokemon_GetForm                            | `0x690CC`     |
| `020690D4`  | `00000010` | BoxPokemon_GetForm                         | `0x690D4`     |
| `020690E4`  | `00000004` | Pokemon_GetBoxPokemon                      | `0x690E4`     |
| `020690E8`  | `00000080` | Pokemon_ShouldLevelUp                      | `0x690E8`     |
| `02069168`  | `000003F0` | Pokemon_GetEvolutionTargetSpecies          | `0x69168`     |
| `02069F9C`  | `00000014` | Pokemon_LoadLevelUpMovesOf                 | `0x69F9C`     |
| `0206AA30`  | `00000054` | SpriteSystem_TrainerClassBackSpriteIndex   | `0x6AA30`     |
| `0206AB30`  | `00000028` | MoveTable_CalcMaxPP                        | `0x6AB30`     |
| `020EBC80`  | `0000020C` | _s32_div_f                                 | `0xEBC80`     |
| `020EBE8C`  | `length`   | _u32_div_f                                 | `0xEBE8C`     |
| `020F433E`  | `000000A4` | BattleParkPrizeList                        | `0xF433E`     |
| `02105C74`  | `00000062` | sMiningItems                               | `0x105C74`    |

</details>


## Overlay 5
> Encounters

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                     | Local Address |
|:-----------:|:----------:|---------------------------------|:-------------:|
| `021D74E0`  | `-`        | Overlay 5                       | `-`           |
| `021ECF14`  | `000000F8` | Egg_CreateEgg                   | `0x15A34`     |
| `021ED00C`  | `000000C0` | Egg_SetInitialData              | `0x15B2C`     |
| `021ED940`  | `00000074` | Egg_CreateHatchedMon            | `0x16460`     |
| `021F4EE4`  | `00000060` | GetTreeEncounterGroup           | `0x1DA04`     |
| `021F5120`  | `00000018` | SixHoursSinceSlathered          | `0x1DC40`     |
| `021F5E30`  | `00000034` | FishingTask_SetFishWait         | `0x1E950`     |
| `021F5F9C`  | `0000000C` | FishingTask_SetNoFishWait       | `0x1EABC`     |
| `021FC644`  | `0000000C` | sHoneyTreeEncounterTableIndexes | `0x25164`     |
| `021FC9AC`  | `0000000C` | sRodTypeHookTimingWindow        | `0x254CC`     |

</details>


## Overlay 6
> Encounters, Shop Menus

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                        | Local Address |
|:-----------:|:----------:|------------------------------------|:-------------:|
| `022396A0`  | `-`        | Overlay 6                          | `-`           |
| `0223BD14`  | `0000015C` | WildEncounters_TryFishingEncounter | `0x2674`      |
| `0223C78C`  | `0000005C` | GetNatureForWildMon                | `0x30EC`      |
| `0223C968`  | `00000104` | CreateWildMon                      | `0x32C8`      |
| `0223CCDC`  | `000000A0` | CreateWildMon_HoneyTree            | `0x363C`      |
| `0223CF14`  | `00000064` | ModifyEncounterRateWithFieldParams | `0x3874`      |
| `0223D4AC`  | `0000015C` | FieldTask_InitShop                 | `0x3E0C`      |
| `0223D608`  | `00000010` | Shop_ShowContextMenu               | `0x3F68`      |
| `0223D618`  | `00000024` | Shop_InitStringUtil                | `0x3F78`      |
| `0223D63C`  | `0000014C` | Shop_InitContextMenu               | `0x3F9C`      |
| `0223D788`  | `00000030` | Shop_SelectContextMenu             | `0x40E8`      |
| `0223D7B8`  | `00000034` | Shop_CloseContextMenu              | `0x4118`      |
| `0223D7EC`  | `0000012C` | Shop_Exit                          | `0x414C`      |
| `0223D918`  | `00000060` | Shop_InitCamera                    | `0x4278`      |
| `0223D978`  | `00000048` | Shop_LoadWindows                   | `0x42D8`      |
| `0223D9C0`  | `00000028` | Shop_DestroyStaticWindows          | `0x4320`      |
| `0223D9E8`  | `000000A4` | Shop_LoadGraphics                  | `0x4348`      |
| `0223DA8C`  | `00000090` | Shop_SetBgPriorities               | `0x43EC`      |
| `0223DB1C`  | `00000048` | Shop_RestoreBgPriorities           | `0x447C`      |
| `0223DB64`  | `0000006C` | Shop_MoveCamera                    | `0x44C4`      |
| `0223DBD0`  | `00000024` | Shop_GetItemId                     | `0x4530`      |
| `0223DBF4`  | `000000FC` | Shop_InitItemsList                 | `0x04554`     |
| `0223DCF0`  | `00000144` | Shop_MenuCursorCallback            | `0x4650`      |
| `0223DE34`  | `0000009C` | Shop_MenuPrintCallback             | `0x4794`      |
| `0223EB2C`  | `00000064` | Shop_PrintExit                     | `0x548C`      |
| `022442C4`  | `00000028` | ?                                  | `0xAC24`      |
| `0224C24C`  | `00000030` | Repel_UpdateSteps                  | `0x12BAC`     |
| `02252080`  | `00000108` | sAccessoryShop_ItemLists           | `0x189E0`     |

</details>


## Overlay 11
> Battle Logic

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                                     | Local Address |
|:-----------:|:----------:|-------------------------------------------------|:-------------:|
| `0222D5C0`  | `-`        | Overlay 11                                      | `-`           |
| `02232F88`  | `0000016C` | BattleScript_CalcMoveDamage                     | `0x59C8`      |
| `022338FC`  | `0000017C` | BtlCmd_CalcExpGain                              | `0x633C`      |
| `02233A78`  | `00000040` | BtlCmd_StartGetExpTask                          | `0x64B8`      |
| `02238BCC`  | `00000058` | BtlCmd_CalcPunishmentPower                      | `0xB60C`      |
| `0223A79C`  | `00000B40` | BattleScript_GetExpTask                         | `0xD1DC`      |
| `0223B2DC`  | `000001C0` | BattleScript_CalcEffortValues                   | `0xDD1C`      |
| `0223BFD8`  | `00000258` | BattleScript_CalcCatchShakes                    | `0xEA18`      |
| `0223FDB0`  | `000006F4` | BattleControllerPlayer_CheckStatusDisruption    | `0x127F0`     |
| `022404A4`  | `00000078` | BattleControllerPlayer_TriggerImmunityAbilities | `0x12EE4`     |
| `0224053C`  | `00000354` | BattleControllerPlayer_CheckMoveHitAccuracy     | `0x12F7C`     |
| `02242B78`  | `000004DC` | BattleSystem_InitBattleMon                      | `0x155B8`     |
| `02246870`  | `00000288` | BattleSystem_CountAbility                       | `0x192B0`     |
| `02246D84`  | `0000005C` | Battler_IgnorableAbility                        | `0x197C4`     |
| `02247418`  | `000001A0` | BattleSystem_TriggerImmunityAbility             | `0x19E58`     |
| `022476DC`  | `00000BC8` | BattleSystem_TriggerEffectOnSwitch              | `0x1A11C`     |
| `0224B310`  | `00000C00` | BattleSystem_CalcMoveDamage                     | `0x1DD50`     |
| `0224BF10`  | `0000002C` | BattleSystem_CalcDamageVariance                 | `0x1E950`     |
| `0224BF3C`  | `00000108` | BattleSystem_CalcCriticalMulti                  | `0x1E97C`     |
| `0225DC28`  | `00000004` | sBasicBallMod                                   | `0x30668`     |

</details>


## Overlay 16
> Trainer AI

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name          | Local Address |
|:-----------:|:----------:|----------------------|:-------------:|
| `021D74E0`  | `-`        | Overlay 16           | `-`           |
| `021F2EE8`  | `000003F4` | TrainerAI_CalcDamage | `0x1BA08`     |

</details>


## Overlay 18
> Underground

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                | Local Address |
|:-----------:|:----------:|----------------------------|:-------------:|
| `022396A0`  | `-`        | Overlay 18                 | `-`            |
| `0223AED4`  | `00000028` | Mining_GetTotalItemWeight  | `0x1834`      |
| `0223AEFC`  | `00000030` | Mining_PickItem            | `0x185C`      |
| `0223B738`  | `0000003C` | Mining_IsItemAtCoordinates | `0x2098`      |
| `0223B774`  | `00000038` | Mining_IsRockAtCoordinates | `0x20D4`      |
| `02250B30`  | `000006A4` | sMiningObjects             | `0x17490`     |

</details>


## Overlay 52

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name     | Local Address |
|:-----------:|:----------:|-----------------|:-------------:|
| `021D74E0`  | `-`        | Overlay 52      | `-`           |
| `021D76F8`  | `000001D8` | sBerryInitTable | `0x218`       |

</details>


## Overlay 76
> Move Reminder

<details>
<summary>Click to expand</summary>

| RAM Address |   Length   | Symbol Name                       | Local Address |
|:-----------:|:----------:|-----------------------------------|:-------------:|
| `021D74E0`  | `-`        | Overlay 76                        | `-`           |
| `021D7B2C`  | `00000054` | MoveReminder_State_ReplaceOldMove | `0x64C`       |

</details>
