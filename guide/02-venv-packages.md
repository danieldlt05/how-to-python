# Virtual Environments & Packages

## Create a virtual environment
'''bash
python -m venv .venv
'''

## Activate
**macOS/Linux**
'''bash
source .venv/bin/activate
'''

**Windows**
'''bash
.venv\Scripts\activate
'''

## Install packages
'''bash
pip install requests
pip freeze > requirements.txt
'''

## Deactivate
'''bash
deactivate
'''

## Notes
If 'python' doesn't work, try 'python3'. On some systems, 'pip' is 'pip3'.
