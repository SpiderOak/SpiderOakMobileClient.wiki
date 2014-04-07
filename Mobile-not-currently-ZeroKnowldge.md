Until recently, mobile platforms were not capable of doing the on-device encryption necessary for SpiderOak's !ZeroKnowledge implementation. In order to provide mobile functionality at all, with minimal exposure, SpiderOak implemented a special server that receives the user's login credentials from our mobile applications, and does the !ZeroKnowledge computation there, exchanging plain-text versions of your content with your mobile device.

The server, and our mobile device's communication with it, is carefully organized to be as secure as possible:
* The dedicated !SpiderOak server supports the latest TLS (https) communication protocol
* The password exists in the !SpiderOak server's memory for the duration of your browsing session, only
* During that time, your password is stored in encrypted memory and never written to an unencrypted disk, drastically reducing the possibility that server intrusion or staff access would yield access to your content or credentials
* The moment your browsing session ends, your password is destroyed and no further trace is left
* Access to the server is highly restricted to select few !SpiderOak personnel

Despite these precautions, use of the server means that your credentials and unencrypted content travel beyond your device, contrary to !ZeroKnowledge principles.

For this reason, we want to be clear that our mobile (and web) access involve extra exposure - albeit, very carefully restricted - that !ZeroKnowledge does not.

As mobile devices become more capable we are working on implementing a full !ZeroKnowledge mobile client.