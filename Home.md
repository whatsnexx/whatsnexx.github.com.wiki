<br/><br/><br/><br/>
## <div align="right"><img src="http://whatsnexx.com/wp-content/themes/whatsnexx/img/logo.png" /><br/><font size="3"><i>whatsnexx API Documentation</i></font></div>


<br/><br/>


* [[TicketBus]]: 

## Getting Started
### 1.1 Intoductiing the API
Whatsnexx provides access to your organization’s information using a simple, powerful, and secure application programming interface, the Web services API (the API). To use this document, you should have a basic familiarity with software development, Web services, and the Whatsnexx solution.
Any functionality described in this guide is available only if your organization has an open and valid account with Whatsnexx.  If you cannot access the features you see in this guide, contact Whatsnexx. 

### 1.2 Encoding
Checks are made for valid UTF-8 sequences. If an invalid sequence is found, the data is presumed to be ISO-8859-1 and converted accordingly to UTF-8. 
Sending data in any other encoding will result in garbage into Whatsnexx. It won’t be dangerous garbage (we will always store valid UTF-8) but it will still be garbage.
### 1.3	User Authentication
Two types of securities exit in the Whatsnexx Gateway.  You can use a Windows Live account to access online management tools (Application User) or a username with a secret key (Ticket Bus User) to call the Ticket Bus API.  When you use the Ticket Bus API, two keys exist: Testing Key and Production Key. Testing Key is limited to call the API, validate security, validate request information and the ticket is dropped without been executed by the Whatsnexx Gateway.  With the Production Key all features of the Ticket Bus API are available.

## Send Event Examples
[PHP](https://github.com/paulsmelser/PHP-Send-Event)  
[C#]()