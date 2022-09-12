# Running the main script
## First launch
### Checking the operating system
Every time you run the script, it makes sure that theoretically it will be able to work with your system.

This stage passes instantly, and at this moment the script understands whether you have Windows 10 or 11, or older editions, for example Windows 7.

If the script cannot recognize your system, it will write to you about it: `We were unable to identify your operating system.`. But you can still try to run the script on your device.

- If you have Windows 8.1 or higher, then the file verification stage will immediately begin.
- If you have Windows 7 or older, the script will try to find and install the "Compatibility Package"

***Compatibility Table***
| Windows version | Compatibility | Powershell |
| ------------- | ------------- | ------------- |
| Windows 11 | Stable | System powershell |
| Windows 10 | Stable | System powershell |
| Windows 8.1 | Stable, but a little slower | System powershell |
| Windows 8  | **Not tested** | System powershell |
| Windows 7  | Stable | **External** powershell |
| Windows Vista  | **Not tested**  | **External** powershell |
| Windows XP | **Not tested**  | **External** powershell |
| **Any x86 system** | **_Not supported_** | --- |

### Installing and checking files
After the last stage is successfully completed, the file verification will begin. It will also pass lightning fast, but not at the first launch.

The script will check for 7-zip and FFmpeg. At the first launch, you probably don't have FFmpeg and Yt-Dlp, but they are in the compressed archive.
> If 7-zip is not found, the script will give you an error

Archives with executable files will be automatically unpacked and deleted to save disk space. **If they are not found after unpacking, the script will also give an error**. This is quite possible if your antivirus considers unpacking the executable files to be dangerous actions.

............

***

> This wiki is still being updated