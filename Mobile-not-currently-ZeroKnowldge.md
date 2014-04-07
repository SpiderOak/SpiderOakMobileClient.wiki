Until recently, mobile platforms were not capable of doing the on-device encryption necessary for SpiderOak's !ZeroKnowledge implementation. In order to provide mobile functionality at all, with minimal exposure, SpiderOak implemented a special server that receives the user's login credentials from our mobile applications and does the !ZeroKnowledge computation there, exchanging plain-text versions of your stored content with your mobile device.

The server, and our mobile application's communication with it, are arranged to be as secure as possible:
* The dedicated !SpiderOak server supports the latest TLS (https) communication protocol
* The password exists in the !SpiderOak server's memory only for the duration of your browsing session
* During that time, your password is stored in encrypted memory and is never written to an unencrypted disk, drastically reducing the possibility that server intrusion or staff access would expose your content or credentials
* The moment your browsing session ends, your password is destroyed and no further trace remains
* Access to the server is highly restricted to a few selected !SpiderOak personnel

Despite these precautions, we want to be clear that the server is used by our mobile (and web) applications, which means that your credentials and unencrypted content will travel beyond your device, albeit in carefully restricted ways, but contrary to !ZeroKnowledge principles.

As mobile devices become more capable we are working on implementing a full !ZeroKnowledge mobile client.