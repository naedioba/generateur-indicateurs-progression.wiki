# Installation

Download the latest version from the [Releases](https://github.com/naedioba/generateur-indicateurs-progression/releases) page.

Two versions exist: a ready-to-use Windows program (.exe), and a Python version for other systems or for changing the code.

### Windows version (.exe) — recommended

No installation: unzip the archive and double-click `Generateur progression.exe`. Python is not required; the manual and fonts are built into the program. The archive also contains the license files `LICENSE` (software) and `LICENCE_DejaVu.txt` (fonts).

On first launch, Windows SmartScreen may show "Windows protected your PC", because the program is not digitally signed. Click **More info**, then **Run anyway**.

### Python version

1. Install Python 3 from python.org, ticking **Add python.exe to PATH**.
2. Install the required library with `python -m pip install pillow`.
3. Put all the program files in one folder, then run `python generateur_progression.py` or double-click that file.

| File | Purpose |
| --- | --- |
| `generateur_progression.py` | The program to run (interface) |
| `moteur_generateur.py` | Drawing of circles and bars |
| `polices\` | The DejaVu fonts used for text, and their license |
| `aide\` | The manual, in French and English |
| `icone.ico` | Window icon (optional) |
| `LICENSE` | The text of the GNU General Public License version 3 |
