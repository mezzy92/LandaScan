# LandaScan Demo

# Project Overview

LandaScan is an AI-powered security log triage tool that analyzes log files using a Qwen language model. It classifies events as BENIGN, SUSPICIOUS, or MALICIOUS, generates CSV and JSON reports, and creates detection rules from suspicious findings.


## Instructions and Screenshots

1. Screenshot 1: Install and Configure
   ```
   pip install -r requirements.txt
   export QWEN_BASE_URL="http://your-server:8000/v1"
   export QWEN_API_KEY="your-api-key"
   ```
2. Screenshot 2: Help Output
   ```
   python logtriage.py --help
   ```
3. Screenshot 3: Full Tool Run
   ```
   python logtriage.py --input ssh_auth_log.txt --output results.csv --rule sigma --rule-out rule.txt
   ```
4. Screenshot 4: Output Files
   Open `results.csv` and `rule.txt` to show the output.
   
6. Screenshot 5: Tests Passing
   ```
   python -m pytest
   ```
7. Screenshot 6: Semgrep Scan
   Run the Semgrep static analysis scan
   ```
   semgrep scan --config auto logtriage.py
   ```
8. Screenshot 8: GitHub Actions
   GitHub Actions:
      Repository: LandaScan
      Actions tab
      Green ✅ Success

## Example run

```
$ python logtriage.py --input ssh_auth_log.txt --rule sigma --rule-out rule.txt
Connected. Model: Qwen/Qwen2.5-Coder-7B-Instruct
Assessing 200 entries from ssh_auth_log.txt ...
  BENIGN     121
  SUSPICIOUS  58
  MALICIOUS   21
Wrote triage_results.csv
Wrote rule.txt
```

# Future Improvements

Future improvements would include support for additional log formats, confidence scoring for classifications, and direct integration with SIEM platforms such as Microsoft Sentinel and Splunk.

