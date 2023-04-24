# You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
## Normally, in order to apply all three elements of the CIA Triad, you would need to employ disparate solutions and integrate them. The problem with this approach is that it can be quite complex and would therefore require considerable time and expertise before you can come up with a complete solution. A better option would be to find a single solution that already incorporates all three elements (and possibly more).
## Let's now discuss some of the popular methods for securing file transfer confidentiality. Encryption is by far the one most closely associated with confidentiality, so let's start with that. Encryption basically renders data unreadable, thereby preserving that data's confidentiality. The data can become readable again only after it's decrypted.
## Encryption solutions are usually grouped into two categories: those that encrypt data-at-rest and those that decrypt data-in-transit. File transfers require both. That's because, as mentioned earlier, threats to file transfer confidentiality exist both while the files are traversing the network (data in transit) and while they're stored on the server (data at rest).
## Data-in-transit encryption is usually achieved through solutions like SSL (e.g. FTPS, HTTPS, WebDAVs) or SSH (e.g. SFTP). On the other hand, data-at-rest encryption is usually achieved through OpenPGP or other disk-level or file-level encryption solutions. When you encrypt data before (while in the sender's server), during (while traversing the network), and after (upon arrival at the recipient's server) a file transfer, you call that end-to-end encryption.
## Recommended read: SSL vs SSH - A Not-So-Technical Comparison
## Another method you can use to secure data confidentiality is authentication. Good authentication can help you restrict access to your confidential data to authorized individuals. If you can implement 2-factor authentication, then that would be even better.
## Integrity in enterprise file transfers
## To achieve data integrity in your file transfers, you can use hash functions and digital signatures, security elements that are readily available in secure file transfer protocols like FTPS, HTTPS, SFTP, and WebDAVs. These solutions will enable file transfer recipients to determine if the files they receive have been tampered along the way.
## Availability in enterprise file transfers
## The best way to ensure (file transfer) service availability is to set up a high availability (HA) cluster. There are two ways to do this. The first one would entail setting up one or more failover server(s) that can immediately take over should the primary server go down. This is known as an active-passive high availability configuration.
## Alternatively, you can set up two or more server (s) in such a way that they are both active servers. This is known as an active-active high availability configuration. The main purpose of an active-active HA configuration is to distribute the workload and reduce the chance of a server from going down due to overload.
## One example is JSCAPE MFT Server, a managed file transfer server that already includes:
## Data-in-motion encryption through secure file transfer protocols like FTPS, SFTP, HTTPS, WebDAVs, AS2 over HTTPS, and OFTP (secured by SSL)
## Data-at-rest encryption through OpenPGP
## End-to-end encryption, which can be achieved through automation-enabling features known as triggers.
## 2-factor authentication
## Data integrity checking mechanisms that employ hash functions and digital signatures.
## Built-in support for High Availability configurations, active-active and active-passive
## Data Loss Prevention (DLP), which automatically detects the presence of sensitive data and take appropriate action (e.g. cancel the download or apply encryption)

# Explain how hashing verifies data integrity using non-technical terms.Hashes are the products of cryptographic algorithms designed to produce a string of characters. Often these strings have a fixed length, regardless of the size of the input data. Take a look at the above chart and you’ll see that both “Fox” and “The red fox jumps over the blue dog” yield the same length output.
## MD5, SHA-1, and SHA-256 are all different hash functions. Software creators often take a file download—like a Linux .iso file, or even a Windows .exe file—and run it through a hash function. They then offer an official list of the hashes on their websites.
## Now compare the second example in the chart to the third, fourth, and fifth. You’ll see that, despite a very minor change in the input data, the resulting hashes are all very different from one another. Even if someone modifies a very small piece of the input data, the hash will change dramatically.


# How is hashing and encryption different? Encryption, on the other hand, is a two-way process that converts plaintext into ciphertext using a cryptographic algorithm and a key. The ciphertext can be decrypted back into plaintext only by someone who possesses the key. Encryption provides confidentiality and can be used to protect sensitive data from unauthorized access
## Hashing is a one-way process that converts a message or data into a fixed-length sequence of characters, called a hash. The hash is unique to the input data and is deterministic, meaning that the same input will always produce the same hash. **Hashing is primarily used to ensure data integrity**, as any changes made to the original data will result in a different hash value. However, hashing does not provide confidentiality, as the original data can't be retrieved from the hash. However, encryption does not guarantee data integrity unless combined with hashing or other methods.

# References
## <https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet>
## <https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/>