# What are the three common stages of the Penetration Testing process and what tasks are performed at each one?
## Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
## Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
## Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

# Explain a “main-in-the-middle proxy” in non-technical terms. In a more digital context, let's say you're sending a letter to your friend. Instead of going directly to your friend, it first goes to a mailman (the proxy) who opens the letter, reads it, maybe even changes the contents, and then re-seals it and delivers it to your friend. In this situation, the mailman is acting as a "man-in-the-middle". He's in between you and your friend, and has the potential to view or even alter the information being exchanged.
## At its core, ZAP is what is known as a “man-in-the-middle proxy.” It stands between the tester’s browser and the web application so that it can intercept and inspect messages sent between browser and web application, modify the contents if needed, and then forward those packets on to the destination. It can be used as a stand-alone application, and as a daemon process.

# What are the 2 spiders available for use in ZAP? The traditional ZAP spider and  ZAP’s AJAX spider

# What situations are they best suited for?The traditional ZAP spider which discovers links by examining the HTML in responses from the web application. This spider is fast, but it is not always effective when exploring an AJAX web application that generates links using JavaScript.
## For AJAX applications, ZAP’s AJAX spider is likely to be more effective. This spider explores the web application by invoking browsers which then follow the links that have been generated. The AJAX spider is slower than the traditional spider and requires additional configuration for use in a “headless” environment.

# References
## <https://www.zaproxy.org/getting-started/>