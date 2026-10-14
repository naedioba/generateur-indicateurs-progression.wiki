# Troubleshooting

| Message or symptom | Cause | Solution |
| --- | --- | --- |
| "Windows protected your PC" | The program is not digitally signed | More info, then Run anyway |
| The antivirus blocks or deletes the .exe | Common false positive for programs packaged with PyInstaller | Allow the file in your antivirus, or use the Python version |
| "Invalid value: …" | A field holds an impossible value (text, negative number, badly written color) | Fix the field shown |
| The text overflows the ring or bar | Text size too large for the shape | Reduce the text size |
| The text appears in a plain, tiny font | Font not found (Python version without the `polices` folder) | Put the `polices` folder back next to the program |
| The transparent background is lost | JPG or BMP format chosen | Choose the PNG format |
| "ModuleNotFoundError" | Library or engine file missing (Python version) | Run `python -m pip install pillow` and keep `moteur_generateur.py` next to the program |
