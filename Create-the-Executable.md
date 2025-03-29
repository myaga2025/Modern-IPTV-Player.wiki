
### Prerequisites
1. Install Python 3.8 or newer on your computer
2. Make sure you have an updated pip

### Steps to Create the Executable
1. Open Command Prompt and navigate to the project folder:
   ```
   cd n:\iptv
   ```

2. Run the build file:
   ```
   build.bat
   ```
   
   Or you can run the commands manually:
   ```
   pip install pyinstaller
   pip install -r requirements.txt
   python build_exe.py
   ```

3. Wait for the build process to complete. The executable will appear in the `dist\Modern_IPTV_Player` folder.

4. You can now copy the entire folder and share it with users.

### Notes
- Make sure all required files and folders exist in the project (resources, translations, etc.).
- If you encounter any problems, please check the log files in the build directory.
