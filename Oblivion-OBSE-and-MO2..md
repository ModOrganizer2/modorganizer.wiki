# Using OBSE with ModOrganizer 2 for MO2 version 2.1.7 or newer
## Warning: this procedure applies to all versions of OBSE (Steam/non Steam).

1. Download OBSE from the official website https://obse.silverlock.org/ , you will ONLY need these files:
  * `obse_1_2_416.dll`  (This is where all the OBSE code actually is)
  * `obse_editor_1_2.dll`  (Used for the Oblivion Construction Set) 
  * `obse_loader.exe`   (**This loader is no longer needed** except for running the Construction Set with OBSE using the `-editor` parameter)
  * `Data` (this only contains an INI file for OBSE and can be optionally installed as a MO2 mod)
2. Place `obse_1_2_416.dll` and `Data` in the Oblivion game folder, the one that contains `Oblivion.exe`
The other files are not needed as they are either source files or are not required for running OBSE from MO2.
2. Open MO2 executable drop-down and select _<Edit...>_ 
3. Select Oblivion.exe, Check the _Force Load Libraries_ and click on the _Configure Libraries_ button
4. Check the pre-populated line with _Oblivion.exe_ and obse_1_2_416.dll.
5. Now MO2 will load the OBSE dll each time you start Oblivion.exe. You **should not** run OBSE obse_loader.exe
6. Profit.