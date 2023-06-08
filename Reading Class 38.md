# Explain how Burp Suite allows us to analyze web application traffic. The primary tool is a proxy designed to allow the analysis and editing of web traffic. The proxy can intercept web requests and responses and read and edit them in real-time before they reach their respective destinations. The proxy itself allows you to configure which domains have their web traffic intercepted and what sort of traffic is shown. For example, intercepting web requests is helpful as you can edit them to test how the website reacts to unusual requests, however intercepting the responses as there’s no real point in editing them.

# What does the Repeater tool allow us to do with requests? Repeater allows you to import a web request and then make manual modifications to it and see the response side by side allowing you to make minor adjustments to attempted exploits and easily see if it’s working. A dashboard feature shows a list of identified issues, although these need to be manually checked for false positives.

# Why might this be a useful tool for an attacker? The attackers my used this to modified there web request, been able to edit and interract with the bed services in a real time, and see what kind of security measures you have inb place.

# References
## <https://www.technipages.com/what-is-burp-suite>