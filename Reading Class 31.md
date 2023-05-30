# What is the main goal of Threat Hunting and how is it different from traditional threat monitoring? Threat hunting is a proactive approach to identifying and mitigating cyber threats that have already entered an organization’s network. It involves actively searching for indicators of compromise (IOC) and signs of malicious activity that may not have been detected by traditional security measures such as antivirus software or firewalls


# What are the four types of YARA rules and what does each one of them use to identify and classify malicious software? String-based rules: These rules use strings of text, either as literal values or as regular expressions, to identify malware. For example, you might use a string-based rule to detect malware that contains a specific string of characters in its code.
## File metadata-based rules: These rules use metadata about the files being analyzed to identify malware. For example, you might use a file metadata-based rule to detect a particular file type or to identify files that have been created or modified within a specific time period.
## Hash-based rules: These rules use cryptographic hashes to identify malware. A cryptographic hash is a unique representation of the contents of a file, and if any part of the file changes, the hash will also change. Hash-based rules can be used to detect malware that has been modified or disguised in an attempt to evade detection.
## Network-based rules: These rules use network traffic data, such as IP addresses or ports, to identify malware. For example, you might use a network-based rule to detect malware that is communicating with a specific IP address or port.


# How are YARA rules similar to how Anti-Virus programs detect malicious software? Here's a comparison of YARA rules and antivirus software:
## Pattern Matching: Both antivirus software and YARA use pattern matching to identify malicious content. Antivirus software scans files and applies pattern matching to identify known malware signatures. YARA rules can do this as well, but they're more flexible and customizable, allowing researchers to create rules based on almost any attribute of the malware.
## Heuristic Analysis: Many modern antivirus solutions use heuristic analysis to identify potential threats, which involves analyzing the behavior of a program to determine if it is likely to be malicious. YARA doesn't inherently do this, but rules can be written to identify behaviors indicative of malware when applied to static analysis data.
## Use of Signatures: Antivirus solutions rely heavily on malware signatures, which are patterns or hashes that uniquely identify a specific piece of malware. YARA rules can also use this approach but often go beyond it by specifying patterns or behaviors that might be common to a whole class of malware.
## Scope: Antivirus software is typically designed to scan an entire system, automatically dealing with any threats it encounters. On the other hand, YARA is generally used to scan specific files or sets of files as part of a malware research or incident response effort.
## Automation: Antivirus programs are designed for automatic, real-time protection of systems, while YARA is more a tool for manual inspection and research, though it can be incorporated into automated systems.
## Updating: Antivirus programs regularly update their databases with new signatures from the vendor. In contrast, YARA rules are typically written by the user or community, though there are also public rule sets available.



# References
## <https://www.geeksforgeeks.org/threat-hunting-using-yara/>
## <https://archerint.com/what-are-yara-rules/>