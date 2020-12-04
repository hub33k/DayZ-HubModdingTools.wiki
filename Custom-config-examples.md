- `scripts/Local/HubMods.bat`

```batch
@echo off

set "GprojToLoad=C:\HubMods\dayz.gproj"

@REM ================================================================

@REM Mods for development

set "ModPrefix=HM"
set "ModName=HubBase"

set "PathModsDevRoot=%PathWorkDrive%\%ModPrefix%"

set "MODS_DEV=%PathModsDevRoot%\HubBase"
set "MODS_DEV=%MODS_DEV%;%PathModsDevRoot%\HubTest"

@REM ================================================================

@REM External mods (like @CF, @VPPAdminTools)

set "PathModsExternalRoot=%PathWorkDrive%\Mods\"

set "MODS_EXTERNAL=%PathModsExternalRoot%@CF"
set "MODS_EXTERNAL=%MODS_EXTERNAL%;%PathModsExternalRoot%@VPPAdminTools"

@REM ================================================================

@REM Mods for Client and Server

set "MODS=%MODS_EXTERNAL%;%MODS_DEV%"

@REM ================================================================
```