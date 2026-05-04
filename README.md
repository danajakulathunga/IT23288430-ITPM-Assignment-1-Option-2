# Assignment 1 - Option 2: Functional and Usability Testing of a Website

This repository contains the automation scripts and manual test documentation for the functional and usability testing of the [PixelsSuite](https://www.pixelssuite.com/) website. This project is part of the IT3040 - ITPM Assignment 2.

## Project Structure

```text
IT23288430/
├── IT23288430_image_preview_test.py                # Playwright automation script
├── IT23288430_execution_results.csv                # Automated test results
├── IT23288430_Manual_Test_Cases_for_Option_2.xlsx  # 35 Manual test scenarios
├── IT23288430_Github_Repo_Link.txt                 # Git repository link
├── README.md                                       # Project documentation
├── IT23288430_results/                             # Test screenshots folder
│   ├── IT23288430_preview_pass.png
│   └── IT23288430_preview_error.png
└── IT23288430_sample.png                           # Sample image for testing
```

## Prerequisites

Ensure you have the following installed on your system:

- **Python 3.14.4**
- **pip** (Python package manager)

## Installation Instructions

1. **Clone the repository:**

   ```bash
   git clone https://github.com/danajakulathunga/IT23288430-ITPM-Assignment-1-Option-2.git
   cd IT23288430-ITPM-Assignment-1-Option-2
   ```
2. **Install required dependencies:**

   ```bash
   python -m pip install playwright openpyxl
   ```
3. **Install Playwright browsers:**

   ```bash
   python -m playwright install
   ```

## Execution Instructions

To run the automated test scenario for image preview functionality, execute the following command in your terminal:

```bash
python IT23288430_image_preview_test.py
```

### Automation Details

- **Feature Tested:** Image format conversion (Preview functionality).
- **Tool Used:** Playwright (Python).
- **Output:** Results are saved in `IT23288430_execution_results.csv` and a full-page screenshot is saved in the `results/` folder.

## Author

- **Name:** Kulathunga R.K.M.D.V.
- **Registration Number:** IT23288430
- **Unit:** IT3040 - ITPM
- **Institute:** SLIIT
