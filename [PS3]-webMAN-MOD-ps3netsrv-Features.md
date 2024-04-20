# Enable the ps3netsrv in webMAN MOD

To enable scanning of remote games, it's required to configure webMAN MOD with the IP address and port of the remote server and activate the game/video streaming in the section 'Scan for content' of [/setup.ps3](https://github.com/aldostools/webMAN-MOD/wiki/Setup-Options).

![](https://private-user-images.githubusercontent.com/974897/304535848-03eac0dc-94eb-4aab-9104-a8410c85cd8b.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTM2NDMxMjAsIm5iZiI6MTcxMzY0MjgyMCwicGF0aCI6Ii85NzQ4OTcvMzA0NTM1ODQ4LTAzZWFjMGRjLTk0ZWItNGFhYi05MTA0LWE4NDEwYzg1Y2Q4Yi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNDIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDQyMFQxOTUzNDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zMzcwMzE2ZGUyZmNiZTdmZmNmNGY5YzdmMzIzMDAyZTdkYzg3OGIwMzRiM2VjNWM0ZDhmNmM0YzU0ZGZlNzFiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.9ObGP0s8_QkWYIEdL2Qm7AGv8JLkGCtwwr2iWVPl4o8)

Source: https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server#webman-mod-settings

***
⚠️ NOTE: ps3netsrv must be running before start webMAN MOD. If ps3netsrv times out during the content scanning, the scan option for that remote server will be auto-disabled until the next reboot.
***

# Sharing A Single Folder

- Sharing a single folder will require one of the webMAN MOD supported content folders like GAMES, PS3ISO, ... to be present inside the folder that you will select.
- Selecting "G:\ " requires at least "G:\PS3ISO" for example.

1. Select **webMAN MOD -> PS3NetSrv Utilities -> Share a single folder**
2. Select the folder that meets the requirements listed before and confirm
3. Select **webMAN MOD -> General Utilities -> Rescan the games and refresh XML**

# Sharing Configured Managed Virtual Folders

- This allows to add even more folders to be scanned & shared for **EACH** webMAN MOD supported content folder like GAMES, PS3ISO, PSXISO, PS2ISO, ...
- To facilitate the management of those "virtual" folders you can use the webMAN MOD Virtual Folder Manager (included in PS Multi Tools)

To use this feature simply :

1. Select **webMAN MOD -> PS3NetSrv Utilities -> Manage virtual folders for ps3netsrv**
2. Select a virtual content directory (GAMES, PS3ISO, PSXISO, PS2ISO, ...) by clicking a button
3. [Please take a look at the supported content for each content directory](https://github.com/aldostools/webMAN-MOD/wiki/~-PS3-NET-Server#content-directories)
4. Add a new folder to be scanned with supported content by clicking "Add a new folder"
5. Optional: You can also add more folders from different locations
6. Optional: Add more content for each virtual content directory
7. When done select **webMAN MOD -> PS3NetSrv Utilities -> Share configured managed virtual folders**
8. Select **webMAN MOD -> General Utilities -> Rescan the games and refresh XML**
