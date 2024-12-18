# macOs and Linux

To run on macOS or Linux machines, you need to execute the command ```chmod +x ./wkhtmltopdf/[Operating System Name]/wkhtmltopdf``` to change the file permissions.  
Additionally, since the build process copies the executable files to a folder named after the operating system, you need to run the command ```umask 0022``` to ensure the copied executable retains the correct permissions.

# Windows

If you are developing on a Windows machine, you need to run Visual Studio in Administrator mode.  
In some cases, you will need to perform the following steps:
- Right-click on the file `./wkhtmltopdf/Windows/wkhtmltopdf.exe`
- Go to "Properties" and click on the "Compatibility" tab
- Then click on "Change settings for all users"
- Check the option "Run this program as an administrator".