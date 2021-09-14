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
