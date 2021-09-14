## Simple Amiga Game Engine documentation

### Prerequisite
To run SAGE programs your Amiga should have CGX/P96 for all graphics rendering, AHI for audio, a TCP/IP stack for network functions and at least Amiga OS 3.1.

### Preambule
SAGE library is still in a development phase, some functions can change in future versions.

### Library management functions
* BOOL SAGE_Init(LONG modules) : init the SAGE library and activate modules, return TRUE on success, FALSE on error.

      Available modules : SMOD_NONE           No module, only core functions (logs, memory, errors, thread)
                          SMOD_VIDEO          Video module (screen, layers, sprites, tiles)
                          SMOD_AUDIO          Audio module (music & sound)
                          SMOD_INPUT          Input module (keyboard, mouse & joystick)
                          SMOD_INTERRUPTION   Interruption module (Timer & IT)
                          SMOD_NETWORK        Network module (UDP & TCP sockets)

* BOOL SAGE_Exit(VOID) : exit SAGE library and release all resources, return TRUE on success, FALSE on error.
* BOOL SAGE_LoadedModule(LONG module) : tell if a module has been loaded.
* STRPTR SAGE_GetVersion(VOID) : return the library version string.
* VOID SAGE_UseAMMX(BOOL activate) : activate/deactivate the AMMX acceleration.
* VOID SAGE_Pause(ULONG ticks) : pause the program for ticks*1/50 of seconds.

### Error management functions
* VOID SAGE_SetError(LONG error) : set the current error code.
* LONG SAGE_GetErrorCode(VOID) : get the last error code.
* STRPTR SAGE_GetErrorString(VOID) : get the last error string.
* VOID SAGE_DisplayError(VOID) : display the last error in console.

### Console log functions

* VOID SAGE_SetLogLevel(LONG level) : set the application log level.

      Available levels : SLOG_ALL          Activate all level
                         SLOG_TRACE        Trace level (lower level)
                         SLOG_DEBUG        Debug level
                         SLOG_INFO         Information level
                         SLOG_WARNING      Warning level
                         SLOG_ERROR        Error level
                         SLOG_FATAL        Fatal level
                         SLOG_OFF          Desactivate all level
                         SLOG_APPLICATION  Application level (higher level, not maskable)

* VOID SAGE_AppliLog(char * format, args...) : print application log in console.
* VOID SAGE_FatalLog(char * format, args...) : print fatal log in console.
* VOID SAGE_ErrorLog(char * format, args...) : print error log in console.
* VOID SAGE_WarningLog(char * format, args...) : print warning log in console.
* VOID SAGE_InfoLog(char * format, args...) : print info log in console.
* VOID SAGE_DebugLog(char * format, args...) : print debug log in console.
* VOID SAGE_TraceLog(char * format, args...) : print trace log in console.
* BOOL SAGE_HasLogLevel(LONG level) : tell if the log level is active.

### Memory management functions

* APTR SAGE_AllocMem(ULONG size) : allocate public memory bloc, return NULL on error.
* APTR SAGE_AllocAlignMem(ULONG size, ULONG align) : allocate aligned public memory bloc, return NULL on error.
* APTR SAGE_AllocChipMem(ULONG size) : allocate chip memory bloc, return NULL on error.
* APTR SAGE_AllocAlignChipMem(ULONG size, ULONG align) : allocate aligned chip memory bloc, return NULL on error.
* APTR SAGE_AllocFastMem(ULONG size) : allocate fast memory bloc, return NULL on error.
* APTR SAGE_AllocAlignFastMem(ULONG size, ULONG align) : allocate aligned fast memory bloc, return NULL on error.
* VOID SAGE_FreeMem(APTR bloc) : release a memory bloc.
* VOID SAGE_ReleaseMem(VOID) : release all reserved memory.
* VOID SAGE_DumpMemory(VOID) : dump the memory list in console.
* ULONG SAGE_AvailMem(VOID) : return the available memory size.
* ULONG SAGE_AvailChipMem(VOID) : return the available chip memory size.
* ULONG SAGE_AvailFastMem(VOID) : return the available fast memory size.
