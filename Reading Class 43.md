# Explain a Sniffing attack using non-technical terms. A sniffing attack is a lot like eavesdropping or wiretapping but in a digital context. Just as someone might try to listen in on your phone conversation without you knowing, a sniffing attack is when someone secretly 'listens' to the digital conversations your computer is having with other systems on a network. This way, they can gather information like your usernames, passwords, credit card details, or other sensitive data.

# What are the two types of sniffing attacks and what are some pros and cons of each approach? a. Passive Sniffing: In a network that is based on a hub infrastructure, all data packets are shared with all systems on a network, but they are intended to be picked up only by the system to which they are addressed. Passive sniffing involves using software to pick up the packets addressed to other systems as well.

## Pros: It's difficult to detect because it just involves listening and not altering or sending data.

## Cons: It is limited to hub-based networks and can't be used on networks that use switches.

## b. Active Sniffing: This type of attack is used on switch-based networks. It involves injecting address resolution packets into the network to flood the switch, turning it into a hub and allowing the attacker to listen to all network traffic.

## Pros: It can be used on modern, switch-based networks.

## Cons: It's more detectable than passive sniffing because it involves sending a lot of data into the network.


# How does encryption protect traffic against sniffing attacks? Encryption protects against sniffing attacks by scrambling the data that's being sent on a network. Imagine if you were having a conversation in code, anyone eavesdropping wouldn't understand what you're saying. That's essentially what encryption does. Even if a sniffer captures the data, all they would get is the scrambled, encrypted data. Without the right 'decryption key' to decode the information, the data is useless to them. This is why using encrypted connections like HTTPS is essential for sensitive data transfer.







# References
## <https://www.greycampus.com/blog/information-security/what-is-a-sniffing-attack-and-how-can-you-defend-itS>