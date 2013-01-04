<br/><br/><br/><br/>
## <div align="right"><img src="http://whatsnexx.com/wp-content/themes/whatsnexx/img/logo.png" /><br/><font size="3"><i>whatsnexx API Documentation</i></font></div>


<br/><br/>


## Pages
* [[1.1 Getting Started]]
* [[TicketBus]]

## Send Event Examples
[PHP](https://github.com/paulsmelser/PHP-Send-Event)  
[C#](https://github.com/paulsmelser/C-Sharp-Example)

## Getting Started
### 1.1 Introducing the API
Whatsnexx provides access to your organization’s information using a simple, powerful, and secure application programming interface, the Web services API (the API). To use this document, you should have a basic familiarity with software development, Web services, and the Whatsnexx solution.
Any functionality described in this guide is available only if your organization has an open and valid account with Whatsnexx.  If you cannot access the features you see in this guide, contact Whatsnexx. 

### 1.2 Encoding
Checks are made for valid UTF-8 sequences. If an invalid sequence is found, the data is presumed to be ISO-8859-1 and converted accordingly to UTF-8. 
Sending data in any other encoding will result in garbage into Whatsnexx. It won’t be dangerous garbage (we will always store valid UTF-8) but it will still be garbage.
### 1.3	User Authentication
Two types of securities exit in the Whatsnexx Gateway.  You can use a Windows Live account to access online management tools (Application User) or a username with a secret key (Ticket Bus User) to call the Ticket Bus API.  When you use the Ticket Bus API, two keys exist: Testing Key and Production Key. Testing Key is limited to call the API, validate security, validate request information and the ticket is dropped without been executed by the Whatsnexx Gateway.  With the Production Key all features of the Ticket Bus API are available.


### 1.4	DATA TYPES
The API uses the following primitive data types for attributes fields:

|Value                    |Description                                                    |
|-------------------------|---------------------------------------------------------------|
|Boolean|Boolean fields have one of these values: true (or 1), or false (or 0).|
|Date Time|Date/Time values (timestamps). Regular Date/Time fields are full timestamps with a precision of one second. They are always displayed in the Coordinated Universal Time (UTC) format. In your client application, you might need to translate the timestamp to a local time zone. <br/>If you specify a Date/Time value in a query, you need to use the UTC format.  See http://www.w3.org/TR/xmlschema-2 for more details. <br/>Development tools differ in the way that they handle time data. Some development tools report the local time, while others report only the Coordinated Universal Time (UTC) time zone. To determine how your development tool handles time values, refer to its documentation.
You can leave off as much of the date as you want and it'll be filled in as needed, e.g.: 2004-04 = 2004-04-01 00:00:00T0<br/>For example, 2002-10-10T12:00:00-05:00 (noon on October 10, 2002, Central Daylight Savings Time as well as Eastern Standard Time in the U.S.) is 2002-10-10T17:00:00Z, five hours later than 2002-10-10T12:00:00Z.|
|Decimal|Fields of this type contain numbers with fractional portion.|
|Integer|Whole number form.|
|String|Character strings. Fields that are of data type string contain text and some have a restriction of 255 characters.|

*********
[TOP](https://github.com/whatsnexx/Whatsnexx/wiki/Home#Home)