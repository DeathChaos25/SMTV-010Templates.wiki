# File reference

## Game\Blueprints\Battle\Table\AI\BattleEnemyAI_t
Defines the `BattleEnemyAI_t` struct type used in the AI data table, containing

## Game\Blueprints\Battle\Table\AI\BattleEnemyAIList
Defines a `BattleEnemyAI_t` data table, containing:
* Logical name of a battle AI (eg 'BtlAI_e000')
* File path of the blueprint class that implements the AI (eg '/Game/Blueprints/Battle/Logic/AI/Enemy/BtlAI_e000.BtlAI_e000_C')
Note that the part before the period refers to the asset file path, and the part after the period refers to the exported class inside the asset.

# Types
## Actor
### BtlAI_Base_C
**Functions**
* ExecuteUbergraph_BtlAI_Base
* ReceiveBeginPlay
* SetStateFinish
* IsFinished
* Seq_Counter
* Seq_Normal
* GetBPIAICommand
* Seq_Lot
#### BtlAI_DemiFiendNkmBase
**Functions**
* ExecuteUbergraph_BtlAI_DemiFiendNkmBase
* SetStateFinish
* Act_FirstAttack
* Act_NkmCommn
* Act_ChoiceChohatsu
* Init
* Act_Chohatsu
* CallActSkill_TarID
* Act_Rate
* CallActSkill_TarEnAnalyze
* ChkAITempFlag
* CallActSkill_TarAI
* ChkMegidoraonRate
* IsValidSkill
* DebugPrintArray
* DebugPrint
* DebugPrint_SkillList
* DebugPrint_ENAnalyze
* ChkCureUseSkill
* Act_ChohatuCure
* ChkValidAttrPLAll_ENAnalyze
* GetPlayerPartyNum
#### BtlAI_e000
**Functions**
* ExecuteUbergraph_BtlAI_e000
* Seq_Normal
### BPM_BattelAI_C

## BattleCalcBase
### BattleCalc_C
# BattleEnemyAI_t