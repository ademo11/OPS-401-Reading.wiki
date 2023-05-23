# What is one of the major advantages of PowerShell Empire? One of its major advantages is that it uses encrypted communication with the command and control server and made it difficult to detect its traffic, especially in large networks.

# What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall? APT group Hades used Empire in its Olympic Destroyer campaign during the 2018 edition of the Winter Olympics in South Korea.
## At the end of 2018, the FIN7 cybercrime group also started to rely on the Empire framework, not just on the Cobalt Strike threat emulation software.

# What are the four main components needed to pull off an attack using PS Empire? Listener: The first main component of PowerShell Empire is the Listener. The Listener is the command and control server that the agents (clients) connect to. Empire supports several types of listeners including HTTP(S) listeners, which will listen for incoming connections from the agents.
## Stager: The stager is the initial payload that is executed on the target system. Stagers are typically very small and their only goal is to establish an initial foothold on the target system by downloading and executing the larger stage (agent). They can be delivered in numerous ways such as through spear phishing emails, malicious websites, or exploiting vulnerabilities on the target system.
## Agent: After the stager executes successfully, it downloads and runs the agent on the target system. The agent is the payload that actually does the work. It is capable of running a wide variety of modules including keyloggers, credential dumpers, lateral movement modules, and much more.
## Modules: The modules are the various scripts and commands that can be run by the agent. They provide the functionality of the agent, and can perform a wide range of tasks from data exfiltration, privilege escalation, persistence, reconnaissance, and lateral movement.

# References
## <https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/>