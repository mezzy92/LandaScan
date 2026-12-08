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
   <img width="658" height="116" alt="Screenshot 2026-12-08 115555" src="https://github.com/user-attachments/assets/35402534-13e6-4837-8e04-3e37741eafd5" />
   <img width="663" height="63" alt="image" src="https://github.com/user-attachments/assets/fa18fcd3-ce6d-4b8c-a063-89495f2e4d38" />



2. Screenshot 2: Help Output
   ```
   python logtriage.py --help
   ```
   <img width="641" height="285" alt="image" src="https://github.com/user-attachments/assets/fe015c75-63ca-4731-999f-62b6ae7c7b93" />

3. Screenshot 3: Full Tool Run 
   ```
   python logtriage.py --input ssh_auth_log.txt --output results.csv --rule sigma --rule-out rule.txt
   ```
   <img width="662" height="132" alt="image" src="https://github.com/user-attachments/assets/9cb1699f-0169-4ecc-9a66-c135287bd134" />

4. Screenshot 4: Output Files
   Open `results.csv` and `rule.txt` to show the output.
   <img width="656" height="232" alt="image" src="https://github.com/user-attachments/assets/c0e0534e-dec1-44b6-bed6-9b8bcb8268dc" />
   <img width="661" height="390" alt="image" src="https://github.com/user-attachments/assets/359e29e7-454b-4c2c-b9b5-93f5fc569295" />
   
6. Screenshot 5: Tests Passing
   ```
   python -m pytest
   ```
   <img width="658" height="148" alt="image" src="https://github.com/user-attachments/assets/ec9cb4af-ee26-4673-b214-70e4c9d4be44" />

7. Screenshot 6: Semgrep Scan
   Run the Semgrep static analysis scan
   ```
   semgrep scan --config auto logtriage.py
   ```
   <img width="655" height="306" alt="image" src="https://github.com/user-attachments/assets/5186691f-1639-4e59-89f0-342efbc1a876" />

8. Screenshot 8: GitHub Actions
   GitHub Actions:
      Repository: LandaScan
      Actions tab
      Green ✅ Success
<img width="975" height="408" alt="image" src="https://github.com/user-attachments/assets/d3aadb36-6265-4642-8aef-a8685d498e84" />
GitHub Actions automatically runs the LandaScan test suite and Semgrep security scan on every push. The workflow completed successfully with a passing status.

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

