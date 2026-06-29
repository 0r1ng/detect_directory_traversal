# Directory Traversal Log Detector

A Python tool for detecting high-confidence directory traversal attacks in web access logs.

This script analyzes Apache/Nginx-style logs and searches for suspicious traversal payloads such as `../`, encoded traversal patterns, sensitive file access attempts, absolute file paths, and common bypass techniques.

## Description

Directory traversal attacks occur when an attacker tries to access files outside the intended web directory by manipulating paths or parameters.

Example attack attempts:

```text
/download?file=../../../../etc/passwd
/view?page=%2e%2e%2f%2e%2e%2fetc%2fshadow
/file?path=..%2f..%2f..%2fwindows%2fwin.ini
```

This tool helps SOC analysts, detection engineers, and security researchers identify possible directory traversal activity from log files while reducing false positives.

## Features

* Detects classic `../` traversal attempts
* Detects URL-encoded traversal payloads
* Detects double-encoded payloads
* Detects Windows and Linux sensitive file paths
* Detects sensitive targets such as `/etc/passwd`, `/etc/shadow`, `.env`, `.git/config`, `web.config`, and `win.ini`
* Supports Apache combined log format
* Supports `.gz` compressed logs
* Scans request path, query parameters, referrer, and user agent
* Provides confidence scoring
* Supports JSON output
* Can filter only successful HTTP responses

## Supported Detection Examples

```text
../../../../etc/passwd
..%2f..%2f..%2fetc%2fpasswd
%2e%2e%2f%2e%2e%2fetc%2fshadow
file:///etc/passwd
C:\Windows\win.ini
/proc/self/environ
/var/log/auth.log
.git/config
.env
web.config
```

## Installation

No external Python libraries are required.

Clone the repository:

```bash
git clone https://github.com/yourname/directory-traversal-log-detector.git
cd directory-traversal-log-detector
```

Make the script executable:

```bash
chmod +x detect_directory_traversal_high_confidence.py
```

## Usage

Scan a single log file:

```bash
python3 detect_directory_traversal_high_confidence.py access.log
```

Save results to a text file:

```bash
python3 detect_directory_traversal_high_confidence.py access.log > traversal_hits.txt
```

Scan multiple log files:

```bash
python3 detect_directory_traversal_high_confidence.py *.log
```

Scan compressed logs:

```bash
python3 detect_directory_traversal_high_confidence.py *.gz
```

Show only successful responses:

```bash
python3 detect_directory_traversal_high_confidence.py --only-success access.log
```

Include medium-confidence findings:

```bash
python3 detect_directory_traversal_high_confidence.py --include-medium access.log
```

Export JSON lines:

```bash
python3 detect_directory_traversal_high_confidence.py --json access.log > traversal_hits.jsonl
```

## Example Test

Create a test log:

```bash
cat > test.log << 'EOF'
178.78.113.5 - - [18/Apr/2023:19:42:00 +0000] "GET /download?file=../../../../etc/passwd HTTP/1.1" 200 2270 "-" "Mozilla/5.0"
178.78.113.5 - - [18/Apr/2023:19:42:01 +0000] "GET /assets/../style.css HTTP/1.1" 200 1000 "-" "Mozilla/5.0"
178.78.113.5 - - [18/Apr/2023:19:42:02 +0000] "GET /view?page=%2e%2e%2f%2e%2e%2fetc%2fshadow HTTP/1.1" 403 120 "-" "Mozilla/5.0"
EOF
```

Run the detector:

```bash
python3 detect_directory_traversal_high_confidence.py test.log
```

The script should detect the malicious `/etc/passwd` and `/etc/shadow` attempts while ignoring the benign `/assets/../style.css` path.

## Example Output

```text
========================================================================================================================
FILE:       access.log
LINE:       1
CONFIDENCE: HIGH
SCORE:      10
IP:         178.78.113.5
TIME:       18/Apr/2023:19:42:00 +0000
METHOD:     GET
STATUS:     200
SOURCE:     request-target
TYPE:       query parameter
PARAM:      file
VALUE:      ../../../../etc/passwd
REASON:     decoded ../ traversal, sensitive target: /etc/passwd
RAW:        178.78.113.5 - - [18/Apr/2023:19:42:00 +0000] "GET /download?file=../../../../etc/passwd HTTP/1.1" 200 2270 "-" "Mozilla/5.0"
```

## Confidence Levels

### High Confidence

A finding is marked as high confidence when the script detects strong evidence such as:

```text
Traversal pattern + sensitive file target
File-like parameter + sensitive file target
Encoded traversal + sensitive file target
Absolute sensitive Linux or Windows path
```

### Medium Confidence

Medium-confidence findings are hidden by default. Use `--include-medium` to display them.

```bash
python3 detect_directory_traversal_high_confidence.py --include-medium access.log
```

## Recommended SOC Usage

This script can be used during:

* SOC alert triage
* Web attack investigation
* Threat hunting
* Incident response
* Detection engineering
* Log review
* CTF and lab analysis

Strong indicators of directory traversal include:

```text
../ + sensitive file
encoded ../ + sensitive file
file parameter + /etc/passwd
path parameter + win.ini
HTTP 200 or 206 response
```

## Limitations

This tool detects suspicious log entries. It does not prove that the attack was successful.

To confirm exploitation, analysts should review:

* HTTP response code
* Response size
* Returned content
* Application behavior
* Web server error logs
* Endpoint or WAF alerts

## Security Notice

Use this tool only on logs and systems that you own or are authorized to analyze.

## License

MIT License
