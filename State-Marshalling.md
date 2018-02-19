# Volatile State:

| Type             | Field                        | Marshalled   | File     |
|------------------|------------------------------|--------------|----------|
| ALGORITHM_VECTOR | g_implementedAlgorithms      | no \[1\]     | Global.{h,c} |
| ALGORITHM_VECTOR | g_toTest                     | no \[2\]     | Global.{h,c} |
| UINT16           | g_rcIndex                    | no [3]       | Global.{h,c} |
| TPM_HANDLE       | g_exclusiveAuditSession      | v1           | Global.{h,c} |
| UINT64           | g_time                       | v1           | Global.{h,c} |
| CLOCK_NONCE      | g_timeEpoch                  | no [4]       | Global.{h,c} |
| BOOL             | g_phEnable                   | v1           | Global.{h,c} |
| BOOL             | g_pcrReConfig                | v1           | Global.{h,c} |
| TPMI_DH_OBJECT   | g_DRTMHandle                 | v1           | Global.h |
| BOOL             | g_DrtmPreStartup             | v1           | Global.h |
| BOOL             | g_StartupLocality3           | v1           | Global.h |
| BOOL             | g_daUsed                     | v1           | Global.h |
| UPDATE_TYPE      | g_updateNV                   | no [5]       | Global.h |
| BOOL             | g_powerWasLost               | v1           | Global.h |
| BOOL             | g_clearOrderly               | no [6]       | Global.h |
| TPM_SU           | g_prevOrderlyState           | v1           | Global.h |
| BOOL             | g_nvOk                       | v1           | Global.h |
| TPM_RC           | g_NvStatus                   | no [7]       | Global.h |
| TPM2B_AUTH       | g_platformUniqueAuthorities  | no [8]       | Global.h |
| TPM2B_AUTH       | g_platformUniqueDetails      | v1           | Global.h |
| ORDERLY_DATA     | go                           | v1           | Global.h |
| STATE_CLEAR_DATA | gc                           | v1           | Global.h |
| STATE_RESET_DATA | gr                           | v1           | Global.h |
| BOOL             | g_manufactured               | v1           | Global.h |
| BOOL             | g_initialized                | v1           | Global.h |
| TPM_HANDLE       | s_sessionHandles[]           | v1           | Global.h |
| TMA_SESSION      | s_attributes[]               | v1           | Global.h |
| TPM_HANDLE       | s_associatedHandles[]        | v1           | Global.h |
| TPM2B_NONCE      | s_nonceCaller[]              | v1           | Global.h |
| TPM2B_AUTH       | s_inputAuthValues[]          | v1           | Global.h |
| SESSION          | *s_usedSessions[]            | no [9]       | Gloabl.h |
| UINT32           | s_encryptSessionIndex        | v1           | Global.h |
| UINT32           | s_decryptSessionIndex        | v1           | Global.h |
| UINT32           | s_auditSessionIndex          | v1           | Global.h |
| TPM2B_DIGEST     | s_cpHashForCommandAudit      | v1           | Global.h |
| BOOL             | s_DAPendingOnNV              | v1           | Global.h |
| UINT64           | s_selfHealTimer              | v1           | Global.h |
| UINT64           | s_lockoutTimer               | v1           | Global.h |
| NV_REF           | s_evictNvEnd                 | v1           | Global.h |
| BYTE             | s_indexOrderlyRam[]          | v1           | Global.h |
| UINT64           | s_maxCounter                 | v1           | Global.h |
| NV_INDEX         | s_cachedNvIndex              | no [10]      | Global.h |
| NV_REF           | s_cachedNvRef                | no [10]      | Global.h |
| BYTE             | *s_cachedNvRamRef            | no [10]      | Global.h |
| OBJECT           | s_objects[]                  | v1           | Global.h |
| PCR              | s_pcrs[]                     | v1           | Global.h |
| SESSION          | s_sessions[]                 | v1           | Global.h |
| UINT32           | s_oldestSavedSession         | v1           | Global.h |
| int              | s_freeSessionSlots           | v1           | Global.h |
| UINT32           | s_actionInputBuffer[]        | no [10]      | Global.h |
| UINT32           | s_actionOutputBuffer[]       | no [10]      | Global.h |
| BOOL             | g_inFailureMode              | v1           | Global.h |
| BOOL             | g_forceFailureMode           | no [11]      | Global.h |
| UINT32           | s_failFunction               | no [12, **v2 ?**] | Global.h |
| UINT32           | s_failLine                   | no [12, **v2 ?**] | Global.h |
| UINT32           | s_failCode                   | no [12, **v2 ?**] | Global.h |
| int              | s_isCanceled                 | no [13]      | PlatformData.h |
| clock_t          | s_realTimePrevious           | no (**investigate DA**)  | PlatformData.h |
| clock_t          | s_tpmTime                    | no (**investigate DA**)  | PlatformData.h |
| BOOL             | s_timerReset                 | no (**investigate DA**)  | PlatformData.h |
| BOOL             | s_timerStopped               | no (**investigate DA**)  | PlatformData.h |
| uint64_t         | s_initClock                  | no [8]            | PlatformData.h |
| unsigned int     | s_adjustRate                 | no [**needed in v2**] | PlatformData.h |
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
[12]: s_failFunction is not used; possible candidates for marshalling in v2 <br/>
[13]: we reset the cancel signal before execution of every command <br/>
[14]: not needed <br/>
[15]: Not supporting turning off NVRAM <br/>
[16]: not used <br/>
[17]: Physical Presence signal must be continuously asserted without interruption by migration <br/>
[18]: only there to check whether the RNG isn't producing anything good <br/>

***

