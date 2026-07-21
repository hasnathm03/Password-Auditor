# Password-Auditor
To analyze passwords against modern cybersecurity standards (NIST SP 800-63B, OWASP) and provide a quantitative strength score along with specific, actionable suggestions for improvement.

Tool Title and Objective
PassAudit : Password Strength Auditor

Objective: To analyze passwords against modern cybersecurity standards (NIST SP 800-63B, OWASP) and provide a quantitative strength score along with specific, actionable suggestions for improvement.

Problem Statement
Most users create passwords that satisfy basic complexity rules (one uppercase, one digit, one symbol) yet remain easy to guess or crack (e.g., Passw0rd!). Traditional rule-based checkers give a false sense of security because they don't measure actual randomness or check against real-world weak password patterns. PassAudit addresses this by scoring passwords using entropy, pattern detection, and blocklist checks — the same principles used in modern authentication security standards — rather than simple rule-matching.

Features of the Tool

Length scoring based on NIST 800-63B minimums (8 / 12 / 16 characters)
Character diversity check (uppercase, lowercase, digits, symbols)
Shannon entropy calculation (bits of randomness)
Common/weak password blocklist check
Sequential pattern detection (e.g. abcd, 1234, qwerty)
Repeated character detection (e.g. aaaa)
Composite 0–100 score with strength label (Weak / Fair / Strong / Very Strong)
Specific, targeted improvement suggestions
Batch mode for analyzing multiple passwords with a summary breakdown
Hidden input mode (no password shown on screen or saved in shell history)
Safe export — plaintext passwords are never written to disk; only masked previews (e.g. Pa******23) appear in JSON/CSV reports

Programming Language and Technologies Used

Language: Python 3
Libraries: re (pattern matching), math (entropy calculation), argparse (CLI interface), getpass (hidden password input), json, csv (report export)
No external/third-party dependencies — built entirely on the Python standard library

System Workflow

User supplies a password (interactive prompt, direct argument, or file of passwords)
Tool calculates length, character class usage, and Shannon entropy
Password is checked against a common-password blocklist and scanned for sequential/repeated patterns
A weighted score (0–100) is computed and mapped to a strength label
Specific suggestions are generated based on which checks failed
Results are displayed on-screen and optionally exported (masked) to JSON/CSV

Flow Diagram Explaining How the Tool Works
(To be inserted as an image — I can generate this now if you'd like; just say so and I'll produce it as a diagram you can drop directly into the report.)

Implementation Details

main.py:  CLI entry point; uses argparse to route --interactive, --password, and --file modes to the scoring engine
modules/scorer.py: core logic: computes character pool size, entropy via length × log2(pool_size), applies weighted scoring (length up to 40 pts, diversity up to 30 pts, entropy up to 20 pts), and applies penalties for common/sequential/repeated patterns
modules/common_passwords.py — embedded blocklist of well-known weak passwords, checked case-insensitively
modules/report.py: formats results for colored console output and exports JSON/CSV without ever including plaintext passwords, only masked previews

Step-by-Step Explanation of the Tool

Run python3 main.py --interactive
Enter a password (input is hidden)
Tool displays masked preview, length, entropy, character types used, and any flags (common password / sequential / repeated)
Tool outputs a 0–100 score and strength label
Tool lists specific suggestions to improve the password
Optionally, run in batch mode with --file passwords.txt to analyze many passwords at once and see a summary count by strength category
Optionally, export results with --json and/or --csv for record-keeping
