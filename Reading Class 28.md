# Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article. To make there activities on the targeted host un traceable, 

# What are three methods by which you can clear logs in a Windows system?  There are a few ways to clear logs in Windows systems. Presented below are the top methods for performing this track-clearing tactic.
## **Clearlogs.exe** One way is to use the clearlogs.exe file, which can be found here. Once access to the target Windows system is obtained, the file needs to be installed and then run to clear the security logs. To run the file, enter the following into a command line prompt:
## **clearlogs.exe -sec** This will clear security logs on the target system. To verify if it has worked, open Event Viewer and check the security logs. Voila!  Please note — if the hacker does not remove clearlogs.exe, it will serve as hard evidence of log tampering. If this occurs in a Windows 10 system or Windows Server 2016, event ID 1102(S) will be displayed as an event, and overlooking this is a common error many beginner hackers make. 
## **Meterpreter** Originally created by Metasploit and Matt “Skape” Miller in 2004, this advanced payload is a type of shell that, without getting too technical, will help to clear all logs in a Windows system in newer versions of Meterpreter. After compromising the system with Metasploit, use a Meterpreter command prompt and enter the following command:
## **Meterpreter > clearev** This will present the ethical hacker with a window stating that all of the security, application and system logs have been cleared. 
## **Windows Event Viewer** Even if auditing has been disabled, it is still smart to clear logs in Windows Event Viewer because actions like disabling auditing will display as an event. To perform this simple task, first navigate to Event Viewer under Windows Logs in the folder tree. In the left-hand pane, right-click on the type of logs you want to clear and select Clear All Events. Boom! Done. 

# What are the four steps in the process of covering your tracks. including disabling auditing, clearing logs, modifying logs and erasing command history.

# Reference
## <https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/>