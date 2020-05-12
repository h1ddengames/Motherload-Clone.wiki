In order to start running tests the following must be done:

1. Right click on the Assets folder > Create > Assembly Definition. This will create an asmdef file in the Assets folder.
2. Select the asmdef file, name it External, then make sure Auto Referenced and Override References are selected.
3. Add Assembly Definition References as required (You can tell an assembly definition reference is required from reading the console)
4. Add Assembly References as required. (You can tell an assembly reference is required when you have third party DLLs that need to be included into your game.
5. Right click on your Scripts folder > Create > Assembly Definition. This will create an asmdef file in the Scripts folder.
6. Select the asmdef file, name it Internal, then make sure Auto Referenced and Override References are selected.
7. Add the same references as the one from the External asmdef file. Include the External asmdef file you created as well.
8. Add the same Assembly References as the External asmdef file.
9. Right click on the Assets folder > Create > Testing > Tests Assembly Folder. This will create a folder for your test scripts.
10. Select the asmdef file, name it Tests, then make sure Auto Referenced and Override References are selected.
11. Add only External and Internal to the Assembly Definition References.
12. Add nunit.framework.dll if it wasn't already included in the Assembly References.