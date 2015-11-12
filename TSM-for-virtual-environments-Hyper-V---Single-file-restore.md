# Installation

Since the software used for file level restore doesn't support SSL we have to use stunnel to encrypt the traffic to/from the TSM server.

* Download stunnel.  It can be found here https://www.stunnel.org/downloads.html

* Install stunnel - Use the default values to start with. It will ask you for details about your organisation. Since we only use stunnel for outgoing traffic it has little importance what you say.  Make sure you answer localhost on the last question though. Example:

#
     You are about to be asked to enter information that will be incorporated
     into your certificate request.
     What you are about to enter is what is called a Distinguished Name or a DN.
     There are quite a few fields but you can leave some blank
     For some fields there will be a default value,
     If you enter '.', the field will be left blank.

     Country Name (2 letter code) [PL]:SE 
     State or Province Name (full name) [Mazovia Province]:Stockholm
     Locality Name (eg, city) [Warsaw]:Stockholm
     Organization Name (eg, company) [Stunnel Developers]:IPnett
     Organizational Unit Name (eg, section) [Provisional CA]:IPnett
     Common Name (FQDN of your server) [localhost]:

* Download the file https://raw.githubusercontent.com/IPnett/cloud-BaaS/master/pki/IPnett-Cloud-Root-CA.pem and put it in C:\Program Files (x86)\stunnel\config\IPnett-Cloud-Root-CA.pem 

* Replace the content of C:\Program Files (x86)\stunnel\config\stunnel.conf with the following:

#
    [cleartext-tsm]
    client = yes
    accept = 127.0.0.1:1800
    connect = tsm1-v4.cloud.ipnett.se:1600
    verify = 2
    checkhost = tsm1.cloud.ipnett.se
    CAfile = C:\Program Files\stunnel\config\IPnett-Cloud-Root-CA.pem

* Run the app "stunnel Service install" from the start menu.  This will install the stunnel service.

* Start the service, either the normal windows way, or by running the app "stunnel Service Start".  The service will start automatically after reboots.

# Usage

Start the "Tivoli Storage Manager Recovery Agent" and give some basic communications information:
#
    Server address:       localhost
    Server port:          1800
    Asnodename            Use this method
    Authentication node:  The node name of your local machine. 
                          (See C:\program files\Tivoli\tsm\baclient\dsm.opt 
                          for nodename)
    Password              Keep the entry blank
                          Put a mark at "Use password access generate"
    Target node:          The node name that owns the backups (cluster node)


