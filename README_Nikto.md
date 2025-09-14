# Vulnerability Scanning with Nikto

## Objective
The objective of this task is to perform a vulnerability scan on a web server using **Nikto**.  
The scan identifies outdated software, missing headers, misconfigurations, and potential security issues.

## Tools Used
- Operating System: Kali Linux
- Tool: Nikto v2.5.0
- Commands: `nikto -h <target>`

## Steps Performed

| Step | Command | Description |
|------|---------|-------------|
| 1 | `sudo apt install nikto -y` | Install Nikto (if not already installed). |
| 2 | `nikto -h http://demo.testfire.net` | Run vulnerability scan against the target web server. |
| 3 | Analyze nikto output | Review the results to identify vulnerabilities and misconfigurations. |

## Findings

| Vulnerability | Description |
|---------------|-------------|
| Missing X-Frame-Options Header | Site vulnerable to clickjacking attacks. |
| Missing X-Content-Type-Options Header | User agent may interpret content incorrectly, enabling MIME-based attacks. |
| Weak HTTP Methods Enabled | Server allows PUT and DELETE which could modify or remove files. |
| Unrestricted HTTP Methods | Server accepts GET, HEAD, POST, PUT, DELETE, OPTIONS, which broadens attack surface. |
| Invalid Response Handling | Server returns valid response to junk HTTP methods (possible false positives). |

## Significance of Scan
- Identifies missing headers critical for securing web applications.  
- Detects dangerous HTTP methods (PUT, DELETE) that could be exploited.  
- Highlights misconfigurations for administrators to fix.  
- Provides insights into overall web server hardening requirements.  

## Conclusion
Nikto successfully scanned the target server (**demo.testfire.net**) and reported potential security issues.  
The scan confirms the importance of securing HTTP headers, disabling unsafe HTTP methods, and monitoring responses.  
Remediation of these issues will enhance the server's security posture.

## Screenshot Evidence
Include the screenshot of the Nikto scan results here.

## Recommendations
- Implement missing security headers (X-Frame-Options, X-Content-Type-Options).  
- Disable unsafe HTTP methods (PUT, DELETE) unless strictly necessary.  
- Restrict allowed HTTP methods to only required ones (e.g., GET, POST).  
- Regularly update and patch web server software.  
- Re-scan periodically to verify vulnerabilities have been remediated.  

## Deliverables
- `nikto_scan_results.txt` → Raw scan results  
- `README.md` → Explanation of scan and findings  
