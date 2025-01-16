Run the following command to activate the virtual environment on MacOS or Linux (including GitHub Codespaces): source aiwins/bin/activate. If you are running this in Windows Subsystem for Linux, run the command source aiwins/Scripts/active. On Windows using CMD or PowerShell, use aiwins\Scripts\activate.bat to activate the virtual environment. Be sure to have the virtual environment active in every console or terminal you use throughout this training!

`source aiwins/bin/activate`

If no need to reset you avd because you had an error

`avd env new`

Generate Random 13 character string

`head /dev/urandom | tr -dc 'A-Z0-9' | head -c 13`