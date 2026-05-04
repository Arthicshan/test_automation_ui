# Test Automation UI - Pixelssuite

This project contains a Playwright automation script for testing the image preview functionality of the Pixelssuite website.

## Website Tested
https://www.pixelssuite.com/convert-to-png

## Test Scenario
The automated test verifies whether a PNG image can be uploaded and displayed correctly in the preview section of the Image Format Conversion feature.

## Tools Used
- Python
- Playwright
- OpenPyXL
- Google Chrome / Chromium

## Installation Steps

1. Install Python 3.11 or above.

2. Open Command Prompt and go to the project folder:
cd /d C:\Users\V.Asvika\Desktop\test_automation_ui\test_automation_ui

3. Upgrade pip:
python -m pip install --upgrade pip

4. Install required dependencies:
pip install playwright openpyxl

5. Install Playwright browsers:
playwright install

## How to Run the Test

python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000

## Expected Output

- execution_results.csv should contain one test result
- results folder should contain preview_pass.png

## Output Files

- execution_results.csv
- results/preview_pass.png

## Test Result

The test passes if the uploaded PNG image is displayed successfully in the preview section.