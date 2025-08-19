🛠️ How to Build the SpineForgePlanner Executable

This guide explains how to build the .exe version of SpineForgePlanner from scratch using PyInstaller. This is useful if you're:

Compiling on a fresh machine

Releasing a new version

Customizing your own fork

📦 1. Set Up Python Environment

Install Python 3.10.11 from [python.org](https://www.python.org/downloads/release/python-31011/)
 and make sure to add it to your system PATH during installation.

❗ Python 3.10 is known to work best. Newer versions may break compatibility.

🧪 2. Create Virtual Environment
In your desired working folder:

python -m venv spineforge-env

Activate the virtual environment:

spineforge-env\Scripts\activate

📥 3. Install Dependencies

Install all required packages using pip:

pip install pydicom numpy pillow pyperclip scipy numpy-stl

⚙️ 4. Run the Build Command

Now either run the batch file below, or run the same commands manually from CMD.

🔁 Batch File Method (Recommended)

Create a .bat file with the following content, and edit paths if necessary:

@echo off
cd /d "C:\Users\bbaha\PythonWorkFolder"

echo Activating virtual environment...
call spineforge-env\Scripts\activate

echo Building executable with PyInstaller...
call spineforge-env\Scripts\pyinstaller.exe --onefile --windowed --icon=SFP.ico --name SpineForgePlanner SFP-Ver0.4.py

echo.
echo ✅ Build complete! Check the "dist" folder for SpineForgePlanner.exe
pause

🖥️ Manual CMD Method

You can alternatively run the same steps manually:

cd /d C:\Users\bbaha\PythonWorkFolder
spineforge-env\Scripts\activate
spineforge-env\Scripts\pyinstaller.exe --onefile --windowed --icon=SFP.ico --name SpineForgePlanner SFP-Ver0.4.py

📁 Output

Your compiled .exe will be located in:

C:\Users\bbaha\PythonWorkFolder\dist\SpineForgePlanner.exe


You do not need the build/ folder for distribution. Only the .exe from dist/.

📫 Support & Feedback

If you encounter issues, [open an issue](https://github.com/AkbulutBB/SpineForgePlanner/issues)
 or contact the developer at:

b.bahadirakbulut@gmail.com

🔗 Latest Releases

You can always find the latest versions here:
📦 https://github.com/AkbulutBB/SpineForgePlanner/releases
