## **First:**
DISM /Online /Cleanup-Image /ScanHealth   - If finds corruption, recommended to do virus scan

### # **IF CORRUPTION FOUND:**
DISM /Online /Cleanup-Image /RestoreHealth


## **Nuclear Option:**

DISM /Apply-Image /ImageFile:wim:e:\sources\install.wim /Index:1 /ApplyDir:C:\


## **Need to do this from Windows portable edition and mount C: drive (or other method to mount C: drive while in offline state)**

Change Windows Version:
Dism /Image:C:\windows /Set-Edition:Datacenter
Dism /Image:C:\windows /Set-Edition:Home
