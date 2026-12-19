<h2> Lecture 13 </h2>

**Topic: emails**

- there are 2 primary server mechanisms that make email possible:
    1. domains executing on MTA (mail transfer agent) server using the SMTP (simple mail transfer protocol)
    2. domains executing an MDA (mail delivery agent) using POP (post office protocol) and/or IMAP (internet message access protocol)
- MTA are responsible (from the user's perspective) for sending their outgoing mail. Email clients like outlook, thunder bird, any web client, gmail, roundcube exc connect to an mta when a user "clicks" send on their email message and the client then passes that message to the MTA server for delivery. 
    - there are many MTAs out there (send mail, postfix, microsoft exchnage novell groupwise ect)
- SMTP is the protocol that enables the communication between clients, their MTA's and also between MTAs. it is the standard that allows different MTA applications to communicate betwen each other. 
- the SMTP protocol provides a set of codes that enables email communication. your email client may look fancy and cool but once your email is sent its just a bunch of strings of text including any attachements. this text is seperated by codes and numbers for identification of the differnt sections of your email. it is because SMTP  was created in the 80s where the users were only scientists, universities, governments so security wasnt really considered which is why we have the issues of spam, email viruses, fake messages that we have today. the default is sending mail/email between mtas in plain text which is insecure -> the transfer between MTAs is plain text. despite this SMTP is reliable and simple as its name emplies. 
- the second mechanism is a POP and or IMAP server. the intention of this server (from the suers prespective) is for incoming messages. a POP/ IMAP server recieves and holds mail for users (like a post office) when a user clicks "get mail" their email software connects to a POP/IMAP server to gather the amil that has been sent to the user. 
- POP's port ->  110 = not encrypted
- TLS pop -> port 995 = encrypted
- IMAP -> port 143
- IMAPS -> port 993
- the mail is usually stored on the server in 1 text file per suer with new message sappended to that file. the primary difference between POP and IMAP mail is the way the server handles your email. POP simply stores the email until you "pop" it, meaning yout email client downloads the mail to your local client and then its removed form the server whereas IMAP is a mechanism for a user to utilize mail directly on the server through an email client interface. the mail is not "popped" and removed from the server, rather it stays on the server and is manipulated remotely by the client. the advantage is one can view/ manipulate their email from several differnet devices, the disadvantage is that allowing a central server controlled by others, to store your email for you.

<line> </line>
# Lecture 13 Summary: Email

## Summary

Email depends on two server mechanisms working together:

### 1. Sending: MTA + SMTP

- An **MTA (Mail Transfer Agent)** handles outgoing mail. When you click "send" in a client (Outlook, Thunderbird, Gmail, Roundcube), the client passes the message to an MTA for delivery.
  - Examples of MTAs: Sendmail, Postfix, Microsoft Exchange, Novell GroupWise.
- **SMTP (Simple Mail Transfer Protocol)** is the protocol that lets clients talk to MTAs, and MTAs talk to each other.
- Under the hood, an email (attachments included) is just text strings divided by codes and numbers that identify each section.
- SMTP was created in the 1980s, when users were mostly scientists, universities and governments, so security wasn't a priority.
  - By default, mail between MTAs travels in **plain text**.
  - This is why spam, email viruses and fake messages exist today.
  - Even so, SMTP is simple and reliable.

### 2. Receiving: MDA + POP/IMAP

- An **MDA (Mail Delivery Agent)** with a **POP** and/or **IMAP** server handles incoming mail.
- It receives and holds mail for users, like a post office, until their client connects to collect it ("get mail").
- Mail is usually stored on the server as one text file per user, with new messages appended.

| Protocol | Port | Encrypted? |
|---|---|---|
| POP | 110 | No |
| POP over TLS | 995 | Yes |
| IMAP | 143 | No (by default) |
| IMAPS | 993 | Yes |

### POP vs. IMAP

- **POP:** The client downloads mail to the local device, and it is then removed from the server.
- **IMAP:** Mail stays on the server and the client manipulates it remotely.
  - *Advantage:* you can view and manage email from multiple devices.
  - *Disadvantage:* a server controlled by someone else stores your email.

---

## Practice Questions

### 🟢 Easy

1. What does MTA stand for?
2. What does SMTP stand for, and what is its main purpose?
3. Which protocol, POP or IMAP, downloads mail to your device and removes it from the server?
4. What port does unencrypted POP use?
5. True or False: By default, mail transferred between MTAs is encrypted.

### 🟡 Medium

6. Name the two primary server mechanisms that make email possible, and state which direction of mail (sending or receiving) each handles.
7. Give three examples of MTA software.
8. Match each port to its protocol: 995, 143, 993, 110.
9. Explain why spam, email viruses and fake messages are such a problem today, with reference to how SMTP was designed.
10. Describe what happens technically between you clicking "send" in your email client and the message reaching the recipient's MTA.

### 🔴 Hard

11. A user checks their email on their phone, laptop and tablet, and wants the same inbox on all three. Which protocol should they use and why? What privacy trade-off do they accept?
12. A user's POP client downloads all their mail to their desktop at work. Later, at home, they can't see those messages. Explain why.
13. A company wants to secure its email infrastructure. Based on the lecture, which parts of the email flow are insecure by default, and which ports should they use for retrieval?
14. Compare and contrast the roles of an MTA and an MDA. Why are two separate server mechanisms needed rather than just one?
15. SMTP is described as "reliable and simple," yet also as insecure. Argue how both can be true, using the history of its creation.

---

## Answer Key

1. Mail Transfer Agent.
2. Simple Mail Transfer Protocol; it enables communication between clients and MTAs, and between MTAs.
3. POP.
4. 110.
5. False (plain text by default).
6. MTA/SMTP handles sending; MDA/POP-IMAP handles receiving.
7. Any three of: Sendmail, Postfix, Microsoft Exchange, Novell GroupWise.
8. 995 = POP over TLS; 143 = IMAP; 993 = IMAPS; 110 = POP.
9. SMTP was built in the 80s for trusted users (scientists, universities, governments), so security wasn't considered.
10. The client passes the message to its MTA, which uses SMTP (text strings divided by codes) to deliver it to the recipient's MTA.
11. IMAP, since mail stays on the server and can be accessed from any device. The trade-off is that someone else's server stores your email.
12. POP removes mail from the server after download, so it exists only on the work desktop.
13. MTA-to-MTA transfer is plain text by default. Use encrypted retrieval ports: 995 (POP over TLS) and 993 (IMAPS).
14. The MTA sends outgoing mail between servers; the MDA holds and delivers incoming mail to users. They separate the sending and receiving responsibilities.
15. It has few commands and a simple design, so it works dependably, but it was built for a small trusted community, so it had no built-in security.

<h2> Lecture 14 </h2>

**Topic: SPF**

- DKIM is another mechanism (domain keys identification mail) which uses a private key to add a digital signiture to authenticate emails sent from a domain. the signiture is verified by SMTP  servers through a published key in yet anoter text record provided by the domain's DNS server. 
- lastly DMARC (domain based message authentication, reporting and conformance) is and email authentication protocol that brings together SPF  and DKIM by including a publish policy on what to do if when authentication fails. as well as includes a reporting mechanism. if for example a message fails, teh policy maybe to reject quaranine or some other directive for email from that domain. as another example, the routing gets reports from the GMAIL server in regards to messages sent to their smtp server from his domain.

**Topic: HTTPS**

- hyper text transfer protocol secure, came about due to the need for information to be transported between clients and servers, without any concern that the information would be intercepted or viewed or modified by a third party somewhere along the commuication path. for example, https enables banking transactions securely and reliable. the question becomes how does it do this? for the answer we have to simply consider encryption and decryption techniques. encryption is simply an overall term that refers to scrambling (in some way) a message such that it becomes intellegable to anyone who might view it. decryption is the act of unscrmbling an encrypted message. this was formally done when the sender and reciever have a "shared secret" between them. 
- symetric key encryption : when the key indicates the method chosen and symmetric indicates the operation for encrption/ decryption is just the inverse of each other.
- in the 1970s the idea of a "public key cryptography" began to emerge. the first publicaly described algorithm was independently discovered by Ron Rivest, Adi Shamir and Leonard Adleman from MIT. the algroithm they came up with is called RSA 
- RSA: is a public key cryptography algorithm. why is it important? 
    1. the problem with systematic key algorithm is that both sender and reciever must know the symetric key in order to communicate securely and on the internet. this is not practical how can you exchnage a symmetric key without fear of interception?

# Lecture 14 Summary: DKIM, DMARC and HTTPS

## Summary

### Email Authentication (continued from SPF)

#### DKIM (DomainKeys Identified Mail)

- Uses a **private key** to add a **digital signature** to emails sent from a domain, so the email can be authenticated.
- The receiving mail server verifies the signature using a **public key** published in another **DNS text (TXT) record** for the domain.

#### DMARC (Domain-based Message Authentication, Reporting and Conformance)

- An email authentication protocol that **brings together SPF and DKIM**.
- Adds a **published policy** that says what to do when authentication fails, for example:
  - Reject the message
  - Quarantine the message
  - Some other directive for email from that domain
- Includes a **reporting mechanism**. For example, a domain owner can receive reports from Gmail's servers about messages sent to Gmail from their domain.

---

### HTTPS (Hyper Text Transfer Protocol Secure)

#### Why it exists

- Information needs to travel between clients and servers without being **intercepted, viewed or modified** by a third party along the way.
- Example: HTTPS makes banking transactions secure and reliable.
- It achieves this through **encryption and decryption**.

#### Key terms

- **Encryption:** scrambling a message so it is unintelligible to anyone who views it.
- **Decryption:** unscrambling an encrypted message.
- Traditionally this worked by the sender and receiver having a **"shared secret"**.

#### Symmetric key encryption

- The **key** determines the method used to scramble the message.
- **Symmetric** means the encryption and decryption operations are the inverse of each other, using the same key.

#### Public key cryptography and RSA

- The idea of **public key cryptography** emerged in the **1970s**.
- The first publicly described algorithm was independently discovered by **Ron Rivest, Adi Shamir and Leonard Adleman** (MIT). It is called **RSA**.
- **Why RSA matters:** with symmetric algorithms, both sender and receiver must know the key to communicate securely. On the internet this is impractical, because there is no safe way to exchange the key without risking interception.

---

## Practice Questions

### 🟢 Easy

1. What does DKIM stand for?
2. What does DMARC stand for?
3. What does the "S" in HTTPS stand for?
4. What is encryption?
5. Who created the RSA algorithm?

### 🟡 Medium

6. How does DKIM authenticate an email, and where does the receiving server get the key to verify it?
7. What are two example policies a DMARC record can specify when a message fails authentication?
8. What two things does DMARC add on top of SPF and DKIM?
9. Why was HTTPS developed? Give a real-world example of where it matters.
10. What does "symmetric" mean in symmetric key encryption?

### 🔴 Hard

11. Explain the difference between the key DKIM uses to sign a message and the key used to verify it. Where does each one live?
12. A domain has SPF and DKIM set up but no DMARC. What is missing, and what could the domain owner not do?
13. Why can't symmetric key encryption alone work well for secure communication over the internet?
14. Explain how public key cryptography addresses the key exchange problem. (Your notes cut off here, so use what you know about RSA.)
15. An attacker intercepts traffic between a user and their bank. Describe the three threats HTTPS protects against, and explain which part of the process stops each one.

---

## Answer Key

1. DomainKeys Identified Mail.
2. Domain-based Message Authentication, Reporting and Conformance.
3. Secure.
4. Scrambling a message so it is unintelligible to anyone who might view it.
5. Ron Rivest, Adi Shamir and Leonard Adleman (MIT).
6. The sender's domain signs the email with a private key. The receiver verifies the signature using a public key published in a DNS TXT record.
7. Any two of: reject, quarantine, or another directive.
8. A published policy for authentication failures, and a reporting mechanism.
9. To move information between clients and servers without it being intercepted, viewed or modified by third parties. Example: online banking.
10. The encryption and decryption operations are inverses of each other, using the same key.
11. The private key signs and stays secret with the domain. The public key verifies and is published in the domain's DNS TXT record so anyone can check signatures.
12. A policy telling receivers what to do on failure, and reports. The owner could not control how failures are handled or see how their domain is being used or abused.
13. Both parties must have the same key, and there is no safe way to exchange it over the internet without risking interception.
14. Each party has a public key (shared openly) and a private key (kept secret). Messages encrypted with the public key can only be decrypted with the private key, so no secret has to be sent in advance.
15. Interception (reading the traffic), viewing, and modification. Encryption keeps the data unreadable to the attacker, which also makes it unusable if they capture it, and the secure connection prevents it from being altered undetected.

<h2> Lecture 15 </h2>

2. the server provides seperate keys for every client that connects and thus no practical way to exchnage these keys between the server and the clients in addition to the issues regarding maintaining rumerous indivisual keys. 
- so the answer is asymetric encryption sheme meaning encyption/decryption is not a simple inverse operation. This is where public key encryption comes in. before we talk about the math that makes this possible, lets look at public key encryption in general. the overall idea : when two people want to communicate securely using public key encryption both parties generate two-keys (a public key and a private key) then each person/party exchanges their public keys with each other. now even if the public keys are intercepted by a third party it does not matter (Which is why they are called public keys) but each indivisual never shares their private keys with anyone. 
- the public keys are used encryption and the private keys are used for decryption. 
- what kind of math makes this happen? we need to start looking at the math functions that are easy to do in one direction but harder to do in teh other.
- modular arithmetic (Clock arithmetic):
    - 5^3 mod 13 = 8, because 125/13 = 9 remainder 8
- suppose we want to send a messsage (m) and we call the exponent (e) and divide by the modulus (n) and the remainder is the encrypted message (c)
    - m^e MOD n = c
- now we need to find something more difficult so that it is harder even for the most powerful computers. the mathematical concept that is hard for computers is "Prime Factorization". every number has a set of prime factors. the bigger the number the harder it is to find the prime factors
    - find prime factors:
    - 15? 3 x 5
    - 697? 17x41
    - 564767? = 7x80681
        - so this takes a lof of time to find especially when number is big
- so if we craete a number by multiplying two very large numbers together we can be assured that if we keep those prime numebrs secret no one will find the prime factorization for the number so now we need to connect this idea to modulur arithmetics
- we do this by using the PHI function which is the number of positive integers < n that are co prime (the only positive integer that divides both numbers in one)
    - PHI[n] = ?
        - condition 1: that any number we count after or consider must be < n
        - condition 2: that the number we choose and n must not have any common divisors, excpet for 1 because it divides with everything
    - ex: PHI (4)
        - lets count from 1-> n-1
            - 1, 2, 3,
        - so the numbers that do not have a common divisior with 4 are: 1 and 3
        - so PHI (4) = 2 (the count of the numbers that remain)

<h2> Lecture 16 </h2>

- Euler's therom:
    - M^PHI[n] = 1 (mod n) for any m or n that do not share a common factor
    - ex: M =5 and N= 3
        - 5^2 = 1 (mod 3), 25/3 = 8 mod 1
    - m ^ed (e = encryption, d= decryption) = m (mod n) 
        - ed depends on PHI[n]
        - ed = kPHI[n] +1
        - d = (kPHI[n] +1) / e
- simple example:
    - bob wants tp create a public/private key pair, steps to do that:
        - 1. pick two prime numbers 
        - 2. find n = pq, lets say p=3 and q=11, pq=33
        - 3. find PHI[n] = (p-1)(q-1) = (3-1)(11-1) = 2(10) = 20
        - 4. choose a prime number (e) as a co prime to PHI[n] and now we found is 20
            - lets say e =7
            - d = k(20) +1 / 7 also k=1 , so d= 3
        - 5. encrypt the message:
            - m^e = c (mod n), m= message , c= encrypted message and lets say we got a message of m =14 then, 
                - 14^7 = c (mod 33)
                    - 14^7/33 = 105413504/33 = 3194348.606
                        - 3194348 x 33 = 10541384
                            - 105413504 - 10541384 = 20 = c
        - 6. how to decrypt the message, you use the following equation: c^d = mod (mod n)
            - c = encrypted message , m = origional message, n = part of public key, in our case, c =20, n =33 and we are trying to find m
            - 20^3 / 33 =? what remainder
                - 20^3/33= 8000/3 = 242.4242
                    - 242 x 3 = 7986
                        - m= 8000 - 7986 = 14 which is the origional message 
- since the public key and private keys are mathematically connected, the third party, knowing N, e and C would have to find PHI[n] which requuires knowing the prime factorization of (n) in order to find (d) for decrypting. if n is serveal hundered digits long it might take several hundred / thousand years to determine even for the fastest computer. 
- how does all of this get implemented in HTTPS:
    - client browser connects on port 443 (https port)
    - SSL "handshake" starts by the client first sending "hello" message that includes things like the versions of SSL/TLS the broswer supports, compression methods supoorted cipher supported ect. to agree apon how to encrypt with each other
    - the server responds with the SSL/TLS version that will be used based on what the clients indicated it supports
    - the server then sends its "signed certificate" to verify its authenticity to the browser and includes the server's public key for the encryption process
    - the broswer verifies the certificate
    - the browser then sends a finished message that includes a digest of all the messages exchanged so far so the server can verify their message exchanges have not been tampered with
    - the server responds with a finished message as well so the client (browser) can also verify as above. at this point what we call the handshake is complete. 
    - now the client (or broswer) generates a random "symetric key" (forward secrecy) and encrypt it with the public key of the server and sends it to the server. 
    - now the client and the server have a shared symmetric key (secret) that has been exchanged securely which is now used for communication and encryotion/decryption. why? symmetric key algorithms are much less somputationally intensive and random keys can be used for sessions which enables forward secrecy.

# Lectures 15 & 16 Summary: Public Key Cryptography, RSA and HTTPS

## Summary

### Lecture 15: Public Key Cryptography and the Math Behind It

#### Why symmetric keys fall short

- A server would need a **separate key for every client**, and there is no practical way to exchange all those keys safely.
- Maintaining numerous individual keys is also a burden.
- The answer is an **asymmetric encryption scheme**: encryption and decryption are **not** simple inverse operations. This is **public key encryption**.

#### The overall idea

1. Both parties generate **two keys**: a **public key** and a **private key**.
2. They **exchange public keys**. It doesn't matter if a third party intercepts them (hence "public").
3. Each party **never shares their private key**.
4. **Public key = encrypts. Private key = decrypts.**

#### The math: easy one way, hard the other way

**Modular arithmetic ("clock arithmetic")**

- Example: 5^3 mod 13 = 8, because 125 / 13 = 9 remainder 8.
- Encryption formula: **m^e mod n = c**
  - m = message, e = exponent, n = modulus, c = encrypted message (the remainder)

**Prime factorization**

- Every number has a set of prime factors. The **bigger the number, the harder it is to factor**.
- Examples: 15 = 3 x 5; 697 = 17 x 41; 564767 = 7 x 80681.
- If you multiply two **very large primes** together and keep the primes secret, no one can realistically find the factorization.

**The PHI (Euler's totient) function**

- PHI(n) = the count of positive integers **less than n** that are **coprime** to n (share no common divisor with n other than 1).
- Conditions:
  1. The number must be less than n.
  2. The number and n must share no common divisor except 1.
- Example: PHI(4)
  - Count from 1 to n-1: 1, 2, 3
  - Coprime to 4: 1 and 3
  - **PHI(4) = 2**

---

### Lecture 16: RSA Worked Example and HTTPS

#### Euler's theorem

- **m^PHI(n) = 1 (mod n)** for any m and n that share no common factor.
  - Example: m = 5, n = 3 gives 5^2 = 25 = 1 (mod 3) (25 / 3 = 8 remainder 1).
- For RSA: **m^(ed) = m (mod n)**, where e = encryption exponent and d = decryption exponent.
  - ed depends on PHI(n): **ed = k·PHI(n) + 1**
  - So **d = (k·PHI(n) + 1) / e**

#### Worked example: Bob creates a key pair

| Step | Action | Example |
|---|---|---|
| 1 | Pick two prime numbers p and q | p = 3, q = 11 |
| 2 | Compute n = pq | n = 33 |
| 3 | Compute PHI(n) = (p-1)(q-1) | (2)(10) = 20 |
| 4 | Choose e coprime to PHI(n), then find d | e = 7; with k = 1, d = (20 + 1) / 7 = 3 |
| 5 | **Encrypt:** c = m^e mod n | m = 14: 14^7 mod 33 = **20** |
| 6 | **Decrypt:** m = c^d mod n | 20^3 mod 33 = 8000 mod 33 = **14** |

- **Public key:** (e, n) = (7, 33). **Private key:** d = 3.
- 14^7 = 105,413,504. Dividing by 33 gives 3,194,348 remainder 20, so c = 20.
- 20^3 = 8000. Dividing by 33 gives 242 remainder 14, which recovers the original message.

#### Why it's secure

- The public and private keys are mathematically linked.
- An attacker who knows **n, e and c** must find **PHI(n)** to get **d**.
- Finding PHI(n) requires the **prime factorization of n**.
- If n is several hundred digits long, this could take **hundreds or thousands of years**, even for the fastest computers.

#### How this is implemented in HTTPS

1. The client browser connects on **port 443** (the HTTPS port).
2. **SSL/TLS handshake begins.** The client sends a **"hello"** message listing the SSL/TLS versions, compression methods, ciphers and so on that it supports, so both sides can agree on how to encrypt.
3. The server responds with the **SSL/TLS version** it will use, based on what the client supports.
4. The server sends its **signed certificate** to prove its authenticity. The certificate includes the server's **public key**.
5. The browser **verifies the certificate**.
6. The browser sends a **"finished" message** containing a **digest of all messages exchanged so far**, so the server can verify nothing was tampered with.
7. The server sends its own **"finished" message** so the client can verify the same thing. **The handshake is now complete.**
8. The client generates a **random symmetric key**, **encrypts it with the server's public key**, and sends it to the server.
9. Both sides now share a **symmetric key** that was exchanged securely, and it is used for all further communication.

**Why switch to symmetric encryption at the end?**
- Symmetric algorithms are **much less computationally intensive** than asymmetric ones.
- Random **per-session keys** enable **forward secrecy**.

---

## Practice Questions

### 🟢 Easy

1. In public key encryption, which key is used to encrypt and which is used to decrypt?
2. Which key must never be shared with anyone?
3. What port does HTTPS use?
4. What does PHI(n) count?
5. What is PHI(4)?

### 🟡 Medium

6. Give two reasons symmetric key encryption is impractical for a server communicating with many clients.
7. Calculate 7^2 mod 10.
8. Why does it not matter if a third party intercepts a public key?
9. Why is prime factorization important to the security of RSA?
10. List the first four steps of the TLS handshake in order.
11. What is the purpose of the server's signed certificate?

### 🔴 Hard

12. Calculate PHI(10), and then use it to verify Euler's theorem for m = 3 and n = 10.
13. Bob chooses p = 5 and q = 11. Find n and PHI(n). If e = 3, find d. Then encrypt the message m = 4.
14. Using the lecture's example (n = 33, d = 3), decrypt the ciphertext c = 20 and show your steps.
15. An attacker knows n, e and c. Explain step by step why they still can't easily recover the message.
16. HTTPS uses public key cryptography to start the connection but then switches to a symmetric key. Explain why it does this instead of using public key encryption for everything.
17. Explain what the "finished" messages in the handshake accomplish, and why each side sends one.
18. Derive why decryption works: starting from ed = k·PHI(n) + 1 and Euler's theorem, explain why m^(ed) = m (mod n).

---

## Answer Key

1. The public key encrypts; the private key decrypts.
2. The private key.
3. Port 443.
4. The number of positive integers less than n that share no common divisor with n other than 1.
5. 2 (the numbers 1 and 3).
6. The server would need a separate key for every client, there is no practical way to exchange those keys safely, and managing numerous individual keys is difficult.
7. 49 mod 10 = 9.
8. Public keys can only encrypt. Decrypting requires the private key, which is never shared.
9. The security depends on factoring n (the product of two secret large primes) being extremely hard. Finding PHI(n), and therefore d, requires knowing those primes.
10. (1) Client sends "hello" with supported versions, ciphers and so on. (2) Server responds with the chosen SSL/TLS version. (3) Server sends its signed certificate and public key. (4) Browser verifies the certificate.
11. It verifies the server's authenticity to the browser, and it carries the server's public key.
12. Numbers 1-9 coprime to 10 are 1, 3, 7, 9, so PHI(10) = 4. Check: 3^4 = 81, and 81 mod 10 = 1, which matches Euler's theorem.
13. n = 55; PHI(n) = (4)(10) = 40. Find d: with k = 2, d = (2(40) + 1) / 3 = 81 / 3 = 27. Encrypt: 4^3 = 64, and 64 mod 55 = 9, so c = 9.
14. c^d mod n = 20^3 mod 33 = 8000 mod 33. 8000 / 33 = 242 remainder 14 (242 x 33 = 7986; 8000 - 7986 = 14). So m = 14.
15. To get d they need PHI(n), which requires factoring n into p and q. With a several-hundred-digit n, this could take hundreds or thousands of years, even for the fastest computers.
16. Asymmetric encryption is far more computationally intensive. Using it only to securely exchange a random symmetric key gives speed for the bulk of the traffic, while per-session random keys support forward secrecy.
17. Each contains a digest of all handshake messages so far. The receiver can verify the messages were not tampered with. Both sides send one so that each can verify the exchange independently.
18. m^(ed) = m^(k·PHI(n) + 1) = (m^PHI(n))^k · m. By Euler's theorem, m^PHI(n) = 1 (mod n), so this becomes 1^k · m = m (mod n).

<h2> Lecture 17 and 18 </h2>

- so the last thing to understand with https is how does authentication work? in the previous lecture in step 4, the server sends it "signed certificate". a server gets this certificate from a signing authority such as verisign, GoDaddy Gootrut digicert, lets encrypt ect. by providing its information to one of those authorities and the certificate authority will verify the information and create a certificate for the server and they will digitally "sign" it. signing is done by encrypting the certificate with the certificate authority's private key.
- so how does your browser know the certificate is legitimate? browsers have the public keys of the certificate authorities. as such they can decrypt the certificate sent by the server and thus verify the authoritie's of the certificate. siging using a private key does not protect the privacy of the message because "everyone" has the public key but it does authenticate the sender because no one else could have created the encrypted certificate that can be decrypted by the public key except (in this case) the certificate authority who signed the server's certificate. also, the message (certificate) is impossible to alter without the certificate authority's private key. therefore, it is authenticated in terms of both the source of the certificate authority and private key. therefore it is authenticated in terms of both the source of the certificate and the data contained within the certificate.
**topic: diffic-hellman**
- it is true that in the past RSA was used for encryption between servers and browsers but nowadays since TLS version 1.3 RSA is only used for authentication. the reason is, in order to be more secure, encryption is more dynamic per connection suing something called the Diffie-Hellman key exchange. 
    - 1. the browser and the server agree on a public prime number and a generator (p=28 and g=5 for example)
        2. browser chooses a private number (a=6 for example) and then calculates a public number to send to the server. 
            - A= g^a mod p, A= 5^6 mod 23 = 8 (the server)
        3. server chooses a private number (b= 15 for example) and calculates a public number to send to the browser 
            - B = g^b mod p, B = 5^15 mod 23 = 19 (the broswer)
        4. the browser calculates a shared secret (s), s= B^a mod p, s= 19^6 mod 23 = 2 (the same shared secret)
        5. the server calculates the shared secret S= A^b mod p, S= 8^15 mod 23 = 2 (same shared secret)

    - a third party level can see the numbers 23, 5, 8, 19 but doesnt know the private numbers so cant calculate teh shared secrets. the secret is then use with the digest of the handshake to generate symmetric keys.
    - this is done for every connection made which provides forward secrecy for any new connection as old secrets are discarded.
- RSA is now only used for the digital signiture of certificate indicating the server's public key belongs to the website's domain and the server digitally signs (with its private key) the handshake which includes the Diffe-Hellman key exchange and thus ensures the designated server is the one the browser now has a shared secret with and the https encrypted traffic can now begin between the browser and the server where the server is fully authenticated.
- also since the private RSA key was never used for creating the shared secret or encrypting it, if the RSA private key ever gets compromised, all previous data remains secure. no "master key" involved in the encryption process between the browser and the server.

**topic: MCP -> Model Content Protocol**
- LLMs are good at interperting natural language but they genrally do not have access to files, databases, APIs ect. suppose you asked "how many users are registered at my video service?" the model wont know. you could copy a database into a model but problems with that its not scalable and would be insufficent not to mention insecure. so, instead we give a model a controlled way to request information it doesnt have. this is why MCP was created and is useful. MCP is an open protocol created by Anthropics that standradizes connections to extrnal tools and data sources. MCP is a client server mechanism when an MCP host or Agent harness connects to discover tools available for use at an MCP server. a common analogy in USB. before USB every device might have its own special connector and communication mechanism unit USB provided a common standard.
- MCP provides a common way for AI applications to discover and use external capabilities. 
- MCP is not an AI model. it doest do any reasoning or write a response. the LLM mdoel brain is responsible for that. th MCP server provides clearly defined tools that an LLM can use such as query a database, retrive info from an API, read a file, perform a calculation ect. an MCP server simply exposes tools and resources to an MCP host or agent Harness (which gets info and send to LLM). for us we will have:
    - an administrator page that is written in PHP and talks to agent harness -> go to MCP client -> fast MCP server -> mariaDB database
- the LLm simply interperts the administrator's questions and decides what information it needs in order to answer and uses the harness to get that information. The model does not connect directly to mariaDB and does not execute SQL. 
- the MCP server exposes the tools available, each tool has a name, a decipher, a definition of parameters and program code that performs an operation and a structural result. the MCP client communicates with the MCP server using the MCP protocol (this is part of the harness provided). the agent harness coordinates the entire process . the MCP archeticure we are going to use mimics applications such as claude code, claude desktop, codex ect. but in a more simplified way
- the agent loop: an example might be an administrator asks: how many users of my application live in regina? in our example:
    - the PHP harness recieves the question
    - the harness asks the MCP server (FastMCP) for its list of tools
    - the MCP server returns the tool definitions including: tool names, descriptions and input parameters
    - the harness sends the administrator's questions and the available tool definition to the LLM
    - the language model might decide it should call a tool in order to get the information needed to answer the question
    - the LLm returns the requested tool call to the agent harness
    - the agent harness sends a tool call request to the MCP server
    - the MCP server executes a controlled SQL query based on the tool called
    - the MCP server returns the query results to the agent harness
    - the agent harness sends the tool result back to the language model
    - the language model uses the result to produce a natural language answer
        - this loop may happen more than once because the LLM may decide it needs to use another tool to answer the question.
    - overal the loop looks like this:
        - you send a question to the LLM, it asks : did the LLM request a tool if no then: LLM gives you final answer
            - if yes then: harness calls MCP tool -> returns tool result to LLM -> repeats process again
- this is the same fundemental tool calling pattern used by more advanced agent systems products such as coding agents provide more tools and safeguards but they do the same general loop process until a given task is complete
- why not let the LLM write arbituary SQL?
    - a general SQL tool would allow the model to:
        - access information it shouldnt access
        - expose password fields
        - modify database records
        - delete tables
        - ect ect
    - the SQL written by a developer for an mcp server allows for both control over what the LLM can do and make the llm more predictable to keep the data secure


# Lectures 17 & 18 Summary: Certificates, Diffie-Hellman and MCP

## Summary

### Lecture 17: HTTPS Authentication and Diffie-Hellman

#### Certificates and certificate authorities (CAs)

- In the TLS handshake, the server sends a **signed certificate**. A server gets one from a **certificate authority**, such as VeriSign, GoDaddy, DigiCert or Let's Encrypt.
- The server gives its information to the CA. The CA **verifies it**, creates a certificate and **digitally signs** it.
- **Signing** is done by encrypting the certificate with the **CA's private key**.

#### How the browser knows a certificate is legitimate

- Browsers already have the **public keys of the CAs**, so they can decrypt the certificate and verify it.
- Signing with a private key does **not** protect privacy, because everyone has the public key.
- It **does authenticate the sender**, because only the CA could have created something its public key can decrypt.
- The certificate **cannot be altered** without the CA's private key.
- So the certificate is authenticated in terms of both its **source** and the **data** it contains.

#### Diffie-Hellman key exchange

- In the past, RSA was used to encrypt traffic between servers and browsers. Since **TLS 1.3**, **RSA is only used for authentication**.
- Encryption is now more dynamic and **per connection**, using the **Diffie-Hellman (DH) key exchange**.

**Steps (example values)**

| Step | Who | Action | Example |
|---|---|---|---|
| 1 | Both | Agree on a public prime **p** and generator **g** | p = 23, g = 5 |
| 2 | Browser | Picks private **a**, sends public **A = g^a mod p** | a = 6, A = 5^6 mod 23 = **8** (sent to server) |
| 3 | Server | Picks private **b**, sends public **B = g^b mod p** | b = 15, B = 5^15 mod 23 = **19** (sent to browser) |
| 4 | Browser | Computes shared secret **s = B^a mod p** | 19^6 mod 23 = **2** |
| 5 | Server | Computes shared secret **s = A^b mod p** | 8^15 mod 23 = **2** |

- Both sides end up with the **same shared secret** without ever sending it.
- A third party sees **23, 5, 8 and 19**, but not the private numbers (a and b), so they cannot calculate the shared secret.
- The secret is combined with the **digest of the handshake** to generate the **symmetric keys**.
- This happens for **every connection**, and old secrets are discarded, which provides **forward secrecy**.

#### Role of RSA now

- RSA is only used for the **digital signature**:
  - The certificate shows that the server's public key belongs to the website's domain.
  - The server **signs the handshake** (including the DH exchange) with its private key. This confirms the browser's shared secret is with the **designated server**.
- The RSA private key is **never used to create or encrypt the shared secret**. If it is ever compromised, **previous data remains secure**.
- There is **no "master key"** in the encryption process.

---

### Lecture 18: MCP (Model Context Protocol)

#### The problem

- LLMs are good at interpreting natural language but generally **cannot access files, databases or APIs**.
- Example: "How many users are registered at my video service?" The model can't know.
- Copying a whole database into the model is **not scalable, inefficient and insecure**.
- Instead, give the model a **controlled way to request information** it doesn't have.

#### What MCP is

- An **open protocol created by Anthropic** that **standardizes connections to external tools and data sources**.
- It is a **client-server mechanism**: an **MCP host / agent harness** connects to an MCP server to **discover available tools**.
- **Analogy: USB.** Before USB, every device had its own connector and communication method. USB provided a common standard. MCP gives AI applications a common way to discover and use external capabilities.
- MCP is **not an AI model**. It does no reasoning and writes no responses. The **LLM** does that.
- An MCP server simply **exposes tools and resources** (query a database, get info from an API, read a file, perform a calculation, and so on).

#### Course architecture

**Admin page (PHP) -> agent harness -> MCP client -> FastMCP server -> MariaDB**

- The LLM interprets the administrator's question and decides what information it needs, then uses the harness to get it.
- The model **does not connect directly to MariaDB** and **does not execute SQL**.
- Each MCP tool has:
  - A **name**
  - A **description**
  - A definition of **input parameters**
  - **Program code** that performs the operation
  - A **structured result**
- The MCP client talks to the MCP server using the MCP protocol (part of the harness).
- The **agent harness coordinates the whole process**. This design mimics apps like Claude Code, Claude Desktop and Codex, in a simpler form.

#### The agent loop

Example question: *"How many users of my application live in Regina?"*

1. The PHP harness receives the question.
2. The harness asks the MCP server (FastMCP) for its **list of tools**.
3. The MCP server returns tool definitions (names, descriptions, input parameters).
4. The harness sends the **question plus the tool definitions** to the LLM.
5. The LLM may decide it should **call a tool**.
6. The LLM returns the requested tool call to the harness.
7. The harness sends a **tool call request** to the MCP server.
8. The MCP server runs a **controlled SQL query** based on that tool.
9. The MCP server returns the **query results** to the harness.
10. The harness sends the **tool result back to the LLM**.
11. The LLM produces a **natural language answer**.

- The loop may **repeat** if the LLM needs another tool.
- **Overall flow:** send question to LLM -> did the LLM request a tool? **No:** final answer. **Yes:** harness calls MCP tool -> result returns to LLM -> repeat.
- More advanced agent products (such as coding agents) use the **same tool-calling pattern** with more tools and safeguards.

#### Why not let the LLM write arbitrary SQL?

- A general SQL tool would allow the model to:
  - Access information it shouldn't
  - Expose password fields
  - Modify database records
  - Delete tables
- **Developer-written SQL inside MCP tools** gives **control** over what the LLM can do, makes it **more predictable** and keeps data **secure**.

---

## Practice Questions

### 🟢 Easy

1. What is a certificate authority? Name two examples.
2. How does a CA sign a certificate?
3. Since TLS 1.3, what is RSA used for in HTTPS?
4. What does MCP stand for, and who created it?
5. What common technology is used as an analogy for MCP?
6. True or False: MCP is an AI model that reasons and writes responses.

### 🟡 Medium

7. How does a browser verify that a server's certificate is legitimate?
8. Signing with a private key does not protect privacy. Why not? What does it protect instead?
9. In Diffie-Hellman, which numbers are public and which are private?
10. Using p = 23 and g = 5, calculate the public value A if the private number is a = 2.
11. What is forward secrecy, and how does Diffie-Hellman provide it?
12. List the components of an MCP tool.
13. Name the roles of these parts of the course architecture: the agent harness, the MCP server and the LLM.
14. Why is copying a database into an LLM a bad solution?

### 🔴 Hard

15. Run Diffie-Hellman with p = 23, g = 5, a = 4 and b = 3. Find A, B and the shared secret computed by each side.
16. A third party sees p, g, A and B during a DH exchange. Why can't they easily work out the shared secret?
17. Explain why a compromised RSA private key does not expose previously recorded HTTPS traffic in TLS 1.3.
18. Explain how the certificate and the server's signature on the handshake work together to prove the browser is talking to the real website and not an imposter.
19. Walk through the full agent loop for the question "How many users live in Regina?", and explain why the loop might run more than once.
20. Why is a developer-written, fixed SQL query inside an MCP tool safer than giving the LLM a general "run any SQL" tool? Give at least three specific risks.
21. The LLM "decides" to use a tool, but the model never connects directly to MariaDB. Explain how the tool actually gets executed and who is responsible for each step.

---

## Answer Key

1. An organization that verifies a server's information and issues a digitally signed certificate. Examples: VeriSign, GoDaddy, DigiCert, Let's Encrypt.
2. By encrypting the certificate with the CA's private key.
3. Authentication only: the digital signature on the certificate and the server's signature on the handshake. It is no longer used for encryption or key exchange.
4. Model Context Protocol; created by Anthropic.
5. USB.
6. False. The LLM reasons and writes responses; MCP only exposes tools and resources.
7. Browsers already hold the CAs' public keys. They use the CA's public key to decrypt (verify) the certificate's signature.
8. Everyone has the public key, so anyone can read what was signed. It authenticates the source, because only the CA's private key could have produced a signature the public key can verify. It also protects integrity, because the certificate can't be altered without that private key.
9. Public: p, g, A and B. Private: a (browser's) and b (server's). The shared secret is also never sent.
10. 5^2 mod 23 = 25 mod 23 = **2**.
11. Forward secrecy means compromising long-term keys doesn't expose past sessions. DH creates fresh secrets for every connection and discards old ones, so there is no master key that unlocks old traffic.
12. A name, a description, input parameters, program code that performs the operation and a structured result.
13. Harness: coordinates the process, talks to the MCP server and passes information to and from the LLM. MCP server: exposes tools and runs the controlled queries. LLM: interprets the question, decides which tools to call and writes the final answer.
14. It is not scalable, is inefficient and is insecure.
15. A = 5^4 mod 23 = 625 mod 23 = **4**. B = 5^3 mod 23 = 125 mod 23 = **10**. Browser: s = B^a = 10^4 mod 23 = 10000 mod 23 = **18**. Server: s = A^b = 4^3 mod 23 = 64 mod 23 = **18**. Both match.
16. To get the secret they would need a or b, which are never sent. Recovering them from A or B means solving a very hard problem (the discrete logarithm problem) when the numbers are large.
17. The RSA private key was never used to create or encrypt the shared secret. The secret came from DH with per-connection private numbers that were discarded, so the RSA key can't be used to recover earlier session keys.
18. The CA-signed certificate proves the public key belongs to the domain. The server signs the handshake (including the DH exchange) with the matching private key. Only the real server holds that private key, so a valid signature proves the shared secret was made with the genuine server.
19. The question goes to the harness; the harness gets tool definitions from the MCP server; the harness sends the question and tools to the LLM; the LLM requests a tool call; the harness sends it to the MCP server; the server runs a controlled SQL query and returns results; the harness passes results to the LLM; the LLM writes the answer. It may loop if the LLM needs more tools or more information to answer fully.
20. Arbitrary SQL could let the model access data it shouldn't, expose password fields, modify records or delete tables. Fixed queries give control and predictability.
21. The LLM only outputs a tool call request. The harness forwards that request to the MCP server via the MCP client. The MCP server runs its pre-written SQL against MariaDB and returns the structured result, which the harness gives back to the LLM.

<h2> lecture 19 and 20 </h2>

- the main
