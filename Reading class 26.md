# You just got a new job as a Cyber Threat Analyst, how would you explain your role to a family member? A Cyber threat analyst is an information security professional who leverages skills and expertise of network engineering to mitigate and avoid cyberattacks on the organization or its employees. They identify vulnerabilities and conduct digital forensics and threat modeling to monitor and tackle threats against organizational infrastructure. also Cyber threat analysts, also known as Cyber intelligence analysts, play a vital role in keeping the enterprise’s sensitive and proprietary information secure. They work across departments and functions to identify and correct flaws in an organization’s security systems, programs, and solutions; and recommend specific measures to improve the overall security posture of an organization.

# Explain what makes PowerShell such an effective attack vector. Attackers can use fileless malware to get around these safeguards by injecting payloads into running applications or by utilizing scripting. PowerShell is an ideal channel for delivering these attacks because of its wide deployment and access to all parts of a host via the .NET framework. Additionally, it is easy to develop scripts applicable for payload delivery, and because PowerShell is a trusted application, it will almost always be allowed to execute scripts with impunity.


# What are two things you can do to mitigate attacks that leverage PowerShell?
## Tracking PowerShell’s activities
### PowerShell is known to enable significant activity logging capabilities. These functions can also be used to detect, defend, and mitigate against the abuse of this tool. System administrators can enable these logging features through Active Directory Group Policy for enterprise-wide implementation.
## Enabling module logging
### Script block logging is an optional feature that generates logs when PowerShell script blocks are invoked. Ensure that the “Log script block invocation start/stop events” feature is enabled to increase the number of logged events.
## Enabling script block logging
### A PowerShell transcription records all input and output from a PowerShell session to a specific location. Depending on the attack routine, this may be of limited use as the feature does not record scripts or direct command invocations.
## Enabling PowerShell transcription
### By enabling these three features and filtering events, a security administrator may be able to analyze PowerShell activity in a system to determine the extent of an intrusion.


# References
## <https://www.spiceworks.com/it-security/vulnerability-management/articles/cyber-threat-analyst-key-jobs-and-salary/>
## <https://www.trendmicro.com/vinfo/us/security/news/cybercrime-and-digital-threats/tracking-detecting-and-thwarting-powershell-based-malware-and-attacks>