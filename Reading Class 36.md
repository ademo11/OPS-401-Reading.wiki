
1. **Cross-Site Scripting (XSS) in non-technical terms:**
   Cross-site scripting, or XSS, is like a con artist tricking the manager of your favorite café into doing something bad to you. The con artist (the attacker) leaves a misleading note (malicious script) at the café (website) for the manager (your browser). If the manager doesn't check the note's source and follows its instructions, they might unknowingly do something harmful to you, like giving away your secret order (personal information) to the con artist.

2. **Three types of XSS attacks:**
   * **Stored XSS:** This is where the misleading note is left at the café and remains there. Every time someone reads it, they might follow the harmful instructions. It's like a booby trap left on a website that keeps working until it's removed.
   
   * **Reflected XSS:** In this case, the con artist gives the harmful note directly to the café's manager, but makes it look like it came from a trusted source. If the manager isn't careful about checking sources, they might believe it and follow the harmful instructions.

   * **DOM-based XSS:** This is a bit trickier. Here, the con artist manipulates the café's layout or structure (the Document Object Model, or DOM, of a webpage) to make the harmful instructions appear from within the café itself. This way, even a manager careful about checking sources might get tricked.

3. **Malicious actions an attacker could perform:**
   If an attacker successfully tricks the café manager with an XSS attack, they could:
   * Steal your secret order: An attacker could steal your personal information, like passwords or credit card details.
   * Impersonate you: They could act as if they're you on the site, doing things like posting messages, making purchases, or changing your settings.
   * Distribute harmful notes: They could use your account to spread the misleading notes further, harming more people.

4. **Security controls to prevent XSS attacks:**
   To prevent the con artist from succeeding:
   * The café manager should always double-check notes: Websites can sanitize inputs by checking and cleaning any user-provided data.
   * Reject suspicious notes: Implement a Content Security Policy (CSP) that only allows scripts from trusted sources to run.
   * Encode the notes: This makes it harder for an attacker to hide harmful instructions in a note.
   * HTTPOnly Cookies: This setting can prevent scripts from accessing sensitive cookie data.
   * Regular security audits: Regular checks can help catch any hidden notes left around the café.

# Reference 
