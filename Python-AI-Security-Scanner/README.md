<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# AI Security Scanner for Python

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-security-audit)

**Author:** Zain Syed  
**Email:** zainalabideen2006@gmail.com

---

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec4e5f6)

---

## Introducing Today's Project!

In this project, I am building a Security Vulnerability Scanner that uses the Google Gemini API to analyze Python code for security flaws. The tool identifies risks such as SQL injection or hardcoded credentials and provides color-coded severity ratings (Low, Medium, High, or Critical) for each finding.

### Key tools and concepts

In this project, I learned how to use the Gemini API to analyze Python code for security vulnerabilities by identifying patterns like SQL injection, hardcoded secrets, and weak cryptography. I focused on crafting structured prompts to ensure the AI provides consistent, actionable responses with clear remediation steps.

### Challenges and wins

This project took me approximately one hour to complete. The most challenging part was refining the security prompt to ensure Gemini consistently returned the specific vulnerability data I needed. It felt rewarding to run the scanner on a real file and see it instantly highlight dangerous SQL injection and hardcoded secrets in bright red.

### Why I did this project

I did this project today because I want to learn how to apply AI to real-world software security challenges. This project met my goals by helping me build a functional tool that uses Gemini to catch critical flaws like SQL injection and hardcoded secrets. Next, I plan to expand the scanner's capabilities to support more programming languages and integrate it into a CI/CD pipeline for automated code reviews.

---

## Connecting to Gemini API

In this step, I'm setting up the Gemini API connection. This involves creating a Python virtual environment, securing a Google AI API key in a .env file, and running a test script to ping the model. I need to do this so I can securely communicate with Gemini and ensure my development environment is ready to handle AI requests.

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec2c3d4)

I verified the connection by running python scanner.py
and Gemini responded with Hello, security scanner! This confirms that it is connected with gemini servers.

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec4e5f6)

My scanner.py file works by sending a code snippet to the Google Gemini API through a structured prompt that defines specific security rules. When I ran it, Gemini identified a hardcoded password

---

## Building the Vulnerability Scanner

In this step, I'm building a vulnerability scanner that uses the Gemini API to read through Python code and spot security mistakes. This will allow me to automatically find and rank risks like hidden passwords or unsafe database queries by their severity level.

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec7h8i9)

The vulnerabilities Gemini detected were Weak Cryptographic Hashing and Insecure Password Storage, specifically pointing out the use of the broken MD5 algorithm. The security prompt I crafted asked for a deep analysis of the code to identify flaws, explain the impact, and provide a secure code fix using modern libraries like bcrypt or argon2. This structured output helps me quickly understand the risk level and implement the necessary security patches to protect user data.

---

## Adding Severity Ratings

In this step, I'm adding severity ratings which help categorize risks from Low to Critical so I can prioritize which security flaws to fix first. I'm also installing colorama to visually highlight these ratings in the terminal, making the scanner's output much easier to read at a glance.

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec0k1l2)

I updated the security prompt to include specific instructions for severity levels, telling Gemini to categorize every vulnerability as Low, Medium, High, or Critical. The add_colors_to_output function works by parsing the AI's response and using the colorama library to wrap the severity text in specific ANSI color codes. When I see CRITICAL in red, it tells me that the code contains a major security flaw, like a hardcoded password or a broken encryption algorithm, that needs to be fixed immediately.

---

## Scanning Real Python Files

In this step, I'm adding file reading capability to my scanner. This involves updating the script to accept command-line arguments, allowing me to pass any Python file path directly into the tool. I need to do this so I can test the scanner on real files, moving beyond hardcoded strings to a more professional, versatile security tool.

![Image](http://learn.nextwork.org/contented_red_clever_iara/uploads/ai-security-audit_sec3n4o5)

I scanned vulnerable.py by running python scanner.py vulnerable.py. The vulnerabilities detected were Hardcoded Credentials, SQL Injection, Weak Cryptographic Hashing, and Command Injection. The scan_file function works by reading the contents of a target Python file and passing that code as a string to the Gemini API for a full security audit.

---

## Wrap-up

---

---
