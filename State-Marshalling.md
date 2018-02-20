# Volatile State:

| Type             | Field                        | Marshaled    | File     |
|------------------|------------------------------|--------------|----------|
| ALGORITHM_VECTOR | g_implementedAlgorithms      | no \[1\]     | Global.{h,c} |
| ALGORITHM_VECTOR | g_toTest                     | no \[2\]     | Global.{h,c} |
| UINT16           | g_rcIndex                    | no [3]       | Global.{h,c} |
| TPM_HANDLE       | g_exclusiveAuditSession      | v1           | Global.{h,c} |
| UINT64           | g_time                       | v1           | Global.{h,c} |
| CLOCK_NONCE      | g_timeEpoch                  | no [4]       | Global.{h,c} |
| BOOL             | g_phEnable                   | v1           | Global.{h,c} |
| BOOL             | g_pcrReConfig                | v1           | Global.{h,c} |
| TPMI_DH_OBJECT   | g_DRTMHandle                 | v1           | Global.{h,c} |
| BOOL             | g_DrtmPreStartup             | v1           | Global.{h,c} |
| BOOL             | g_StartupLocality3           | v1           | Global.{h,c} |
| BOOL             | g_daUsed                     | v1           | Global.{h,c} |
| UPDATE_TYPE      | g_updateNV                   | no [5]       | Global.{h,c} |
| BOOL             | g_powerWasLost               | v1           | Global.{h,c} |
| BOOL             | g_clearOrderly               | no [6]       | Global.{h,c} |
| TPM_SU           | g_prevOrderlyState           | v1           | Global.{h,c} |
| BOOL             | g_nvOk                       | v1           | Global.{h,c} |
| TPM_RC           | g_NvStatus                   | no [7]       | Global.{h,c} |
| TPM2B_AUTH       | g_platformUniqueAuthorities  | no [8]       | Global.h |
| TPM2B_AUTH       | g_platformUniqueDetails      | v1           | Global.{h,c} |
| ORDERLY_DATA     | go                           | v1           | Global.{h,c} |
| STATE_CLEAR_DATA | gc                           | v1           | Global.{h,c} |
| STATE_RESET_DATA | gr                           | v1           | Global.{h,c} |
| BOOL             | g_manufactured               | v1           | Global.{h,c} |
| BOOL             | g_initialized                | v1           | Global.{h,c} |
| TPM_HANDLE       | s_sessionHandles[]           | v1           | Global.{h,c} |
| TMA_SESSION      | s_attributes[]               | v1           | Global.{h,c} |
| TPM_HANDLE       | s_associatedHandles[]        | v1           | Global.{h,c} |
| TPM2B_NONCE      | s_nonceCaller[]              | v1           | Global.{h,c} |
| TPM2B_AUTH       | s_inputAuthValues[]          | v1           | Global.{h,c} |
| SESSION          | *s_usedSessions[]            | no [9]       | Global.{h,c} |
| UINT32           | s_encryptSessionIndex        | v1           | Global.{h,c} |
| UINT32           | s_decryptSessionIndex        | v1           | Global.{h,c} |
| UINT32           | s_auditSessionIndex          | v1           | Global.{h,c} |
| TPM2B_DIGEST     | s_cpHashForCommandAudit      | v1           | Global.{h,c} |
| BOOL             | s_DAPendingOnNV              | v1           | Global.{h,c} |
| UINT64           | s_selfHealTimer              | v1           | Global.{h,c} |
| UINT64           | s_lockoutTimer               | v1           | Global.{h,c} |
| NV_REF           | s_evictNvEnd                 | v1           | Global.{h,c} |
| BYTE             | s_indexOrderlyRam[]          | v1           | Global.{h,c} |
| UINT64           | s_maxCounter                 | v1           | Global.{h,c} |
| NV_INDEX         | s_cachedNvIndex              | no [10]      | Global.{h,c} |
| NV_REF           | s_cachedNvRef                | no [10]      | Global.{h,c} |
| BYTE             | *s_cachedNvRamRef            | no [10]      | Global.{h,c} |
| OBJECT           | s_objects[]                  | v1           | Global.{h,c} |
| PCR              | s_pcrs[]                     | v1           | Global.{h,c} |
| SESSION          | s_sessions[]                 | v1           | Global.{h,c} |
| UINT32           | s_oldestSavedSession         | v1           | Global.{h,c} |
| int              | s_freeSessionSlots           | v1           | Global.{h,c} |
| UINT32           | s_actionInputBuffer[]        | no [10]      | Global.{h,c} |
| UINT32           | s_actionOutputBuffer[]       | no [10]      | Global.{h,c} |
| BOOL             | g_inFailureMode              | v1           | Global.{h,c} |
| BOOL             | g_forceFailureMode           | no [11]      | Global.{h,c} |
| UINT32           | s_failFunction               | v2 [12]      | Global.{h,c} |
| UINT32           | s_failLine                   | v2           | Global.{h,c} |
| UINT32           | s_failCode                   | v2           | Global.{h,c} |
| int              | s_isCanceled                 | no [13]      | PlatformData.{h,c} |
| clock_t          | s_realTimePrevious           | v2           | PlatformData.{h,c} |
| clock_t          | s_tpmTime                    | v2           | PlatformData.{h,c} |
| BOOL             | s_timerReset                 | v2           | PlatformData.{h,c} |
| BOOL             | s_timerStopped               | v2           | PlatformData.{h,c} |
| uint64_t         | s_initClock                  | no [8]       | PlatformData.h |
| unsigned int     | s_adjustRate                 | v2           | PlatformData.h |
| unsigned char    | s_locality                   | no [14]      | PlatformData.h |
| FILE             | *s_NVFile                    | no [14]      | PlatformData.h |
| BOOL             | s_NvIsAvailable              | no [15]      | PlatformData.h |
| BOOL             | s_NV_unrecoverable           | no [16]      | PlatformData.h |
| BOOL             | s_NV_recoverable             | no [16]      | PlatformData.h |
| BOOL             | s_physicalPresence           | no [17]      | PlatformData.h |
| BOOL             | s_powerLost                  | no           | PlatformData.h |
| uint32_t         | lastEntropy                  | no [18]      | PlatformData.h |
| int              | firstValue                   | no [18]      | PlatformData.h |

\[1\]: Dependent on configuration; we allow _some_ changes to reconfiguration, so may not use this one for testing<br/>
\[2\]: Copy of g_implementedAlgorithms<br/>
[3]: Array of constants <br/>
[4]: Not available unless CLOCK_STOPS is #defined <br/>
[5]: Valid only during execution of a single command. ExecuteCommand() initializes it and tests it near end.<br/>
[6]: Valid only during execution of a single command. ExecuteCommand() initializes it and tests it near end.<br/>
[7]: valid only during execution of a single command. ExecuteCommand() initializes it. <br/>
[8]: Not used anywhere <br/>
[9]: Not used anywhere <br/>
[10]: valid only during execution of a single command. ExecuteCommand() initializes it. <br/>
[11]: Not used; only used if SIMULATION is #defined <br/>
[12]: s_failFunction is currently not used <br/>
[13]: we reset the cancel signal before execution of every command <br/>
[14]: not needed <br/>
[15]: Not supporting turning off NVRAM <br/>
[16]: not used <br/>
[17]: Physical Presence signal must be continuously asserted without interruption by migration <br/>
[18]: only there to check whether the RNG isn't producing anything good <br/>

***

# Permanent State

## PERSISTENT_DATA (Global.h)

| Type             | Field                        | v1 Offsets |
|------------------|------------------------------|------------|
| NvHeader         | nvHeader                     | 0          |
| BOOL             | disableClear                 | 8          |
| TPMI_ALG_HASH    | ownerAlg                     | 12         |
| TPMI_ALG_HASH    | endorsementAlg               | 14         |
| TPMI_ALG_HASH    | lockoutAlg                   | 16         |
| TPM2B_DIGEST     | ownerPolicy                  | 18         |
| TPM2B_DIGEST     | endorsementPolicy            | 68         |
| TPM2B_DIGEST     | lockoutPolicy                | 118        |
| TPM2B_AUTH       | ownerAuth                    | 168        |
| TPM2B_AUTH       | endorsementAuth              | 218        |
| TPM2B_AUTH       | lockoutAuth                  | 268        |
| TPM2B_SEED       | EPSeed                       | 318        |
| TPM2B_SEED       | SPSeed                       | 384        |
| TPM2B_SEED       | PPSeed                       | 450        |
| TPM2B_PROOF      | phProof                      | 516        |
| TPM2B_PROOF      | shProof                      | 582        |
| TPM2B_PROOF      | ehProof                      | 648        |
| UINT32           | _pad1                        |            |
| UINT64           | totalResetCount              | 720        |
| UINT32           | resetCount                   | 728        |
| PCR_POLICY       | pcrPolicies                  | 732        |
| TPML_PCR_SELECTION | pcrAllocated               | 784        |
| BYTE               | ppList                     | 808        |
| UINT32             | failedTries                | 824        |
| UINT32             | maxTries                   | 
| UINT32             | recoveryTime               | 832        |
| UINT32             | lockoutRecovery            | 836        |
| BOOL               | lockoutAuthEnabled         | 840        |
| TPM_SU             | orderlyState               | 844        |
| BYTE               | auditCommands              | 846        |
| TPMI_ALG_HASH      | auditHashAlg               | 860        |
| UINT64             | auditCounter               | 864        |
| UINT32             | algorithmSet               | 872        |
| UINT32             | firmwareV1                 | 876        |
| UINT32             | firmwareV2                 | 880        |
| CLOCK_NONCE        | timeEpoch                  | 884        |
|                    |                            | 888        |

## ORDERLY_DATA

| Type             | Field               | v1 Offsets |
|------------------|---------------------|------------|
| NvHeader         | nvHeader            | 0          |
| UINT64           | clock               | 8          |
| TPMI_YES_NO      | clockSafe           | 16         |
| UINT32           | _pad1               |
| DRBG_STATE       | drbgState           | 24         |
| UINT64           | selfHealTimer       | 104        |
| UINT64           | lockoutTimer        | 112        |
| UINT64           | time                | 120        |
|                  |                     | 128        |

## STATE_CLEAR_DATA

| Type             | Field             | v1 Offsets   |
|------------------|-------------------|--------------|
| NvHeader         | nvHeader          | 0            |
| BOOL             | shEnable          | 8            |
| BOOL             | ehEnable          | 12           |
| BOOL             | phEnableNV        | 16           |
| TPMI_ALG_HASH    | platformAlg       | 20           |
| TPM2B_DIGEST     | platformPolicy    | 22           |
| TPM2B_AUTH       | platformAuth      | 72           |
| PCR_SAVE         | pcrSave           | 124          |
| PCR_AUTHVALUE    | pcrAuthValues     | 1728         |
|                  |                   | 1780         |

## STATE_RESET_DATA

| Type             | Field                        | v1 Offsets |
|------------------|------------------------------|------------|
| NvHeader         | nvHeader                     | 0          |
| TPM2B_PROOF      | nullProof                    | 8          |
| TPM2B_SEED       | nullSeed                     | 74         |
| UINT32           | clearCount                   | 140        |
| UINT64           | objectContextID              | 144        |
| BYTE             | contextArray[]               | 152        |
| CONTEXT_COUNTER  | contextCounter               | 216        |
| TPM2B_DIGEST     | commandAuditDigest           | 224        |
| UINT32           | restartCount                 | 276        |
| UINT32           | pcrCounter                   | 280        |
| UINT32           | _pad2                        | 284        |
| UINT64           | commitCounter                | 288        |
| TPM2B_NONCE      | commitNonce                  | 296        |
| BYTE             | commitArray[16]              | 346        |
|                  |                              | 368        |
