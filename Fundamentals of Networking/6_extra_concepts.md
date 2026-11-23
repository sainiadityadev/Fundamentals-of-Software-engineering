## How Email system works?
when an email is send to `aditya@sainiaditya.in`, we must know following:<br>
Which server handles mail for `@sainiaditya.in`?<br>
What is the IP address of that server?

The first thing happen when we send email is, the sender's server perform DNS lookup for `MX` and `A` record<br>
`MX` Lookup<br>
what is the `MX` record for `sainiaditya.in`<br>
Answer is `mailserver.sainiaditya.in`

Second step is `A` record lookup<br>
what is the IP address correspond to `mailserver.sainiaditya.in`<br>
Answer is `2.3.4.5`

Now the sender's server open TCP connection to `2.3.4.5` and send mail via `SMTP` protocol.

### Email authentication system
Anyone can claim to be sending from any address<br>
Three DNS-based mechanisms were added later to authenticate senders: `SPF`, `DKIM`, and `DMARC`.

#### SPF
The domain(`sainiaditya.in`) owner publishes a list of SMTP servers(`sendmail1.in`, `sendmail2.in`) <br>allowed to send mail for that domain, as a `TXT` record in DNS.<br>
**How it works?**<br>
Mail arrives claiming to be from `sainiaditya.in`<br>
receiver checks `SPF` record for `sainiaditya.in` and get a list of SMTP servers.<br>
receiver compares with the IP address of sender's SMTP server, if it not match, mail fails the `SPF`.

#### DKIM
The sending server digitally signs the message; <br>the receiver verifies the signature using a public key published in `TXT` record of DNS.<br>
**How it works?**<br>
Sending server computes the hash of header and body, then sign the hash using domain's(`sainiaditya.in`) private key.<br>
Receiver looks up at `TXT` record and gets the public key and verifies the signature.<br>
If some hacker forges the mail, `DKIM` verification fails.

#### DMARC
`SPF` and `DKIM` produce pass/fail results, but they don’t say what to do, if any of `SPF` or `DKIM` fails.<br>
If both fails `DMARC` also fails<br>
`DMARC` is the domain(`sainiaditya.in`) owner’s policy,<br> which tells “If `SPF` or `DKIM` fail, what should the receiver do?”<br>
There are 3 policies:<br>
* `none` : take no action deliver anyway<br>
* `quarantine` : put in spam folder
* `reject` : refuse the mail

### Email Protocols

#### SMTP
SMTP is a push protocol, it only transfer mail from one server to another<br>
It just delivers the mail into mailbox<br>
It works over TCP.

#### IMAP
IMAP reads the mail from mailbox<br>


## Bastion Host (Jump Host)
The problem: reaching resources inside private networks<br>
Why resources are kept private?<br>
To prevent attacks and unauthorized access to servers<br>

One option is to use VPN, but VPN often gives broad access once connected.

Another option is to use Bastion Host.<br>
Bastion host acts as an entry point,<br>
You connect to the bastion first, and from there you reach only the resources you are authorized to access.

From local machine SSH into Bastion<br>
From Bastion, connect to private resources, <br> 
it could be another SSH or local port forwarding tunnel

#### SSH Jump
SSH jump is connecting to a host through another host.
```
ssh -J user@bastion user@private-server
```

#### Local port forwarding
What this tells SSH:<br>
“Listen on my laptop’s port 3306.”<br>
“Whenever traffic arrives there, securely forward it through the SSH tunnel to the bastion, which sends it to private-db:3306.”
```
ssh -L 3306:private-db:3306 user@bastion
```