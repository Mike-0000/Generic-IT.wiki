**First:**
DISM /Online /Cleanup-Image /ScanHealth   - If finds corruption, recommended to do virus scan

**IF CORRUPTION FOUND:**
DISM /Online /Cleanup-Image /RestoreHealth

Nuclear Option:
DISM /Apply-Image /ImageFile:wim:e:\sources\install.wim /Index:1 /ApplyDir:C:\