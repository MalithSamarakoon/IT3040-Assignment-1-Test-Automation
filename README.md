# Setup Instructions

## Install dependencies
```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

## Run tests

```bash
python test_automation.py --excel "test_automation/Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

---