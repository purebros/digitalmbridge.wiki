SMS CAMPAIGNS

http://wesend2.com/hermes/campaign-sms/index

`http://wesend2.com/hermes/campaign-sms/create`

![SMS TEXT](https://github.com/purebros/digitalmbridge/blob/main/img/sms%20campaigns.jpg)

An SMS is a simple text message. There are several aspects and tools that our system has and offers that make the use of SMS very efficient and rich in marketing campaigns.

Ermes Pro provides the ability to:

* Create SMS campaigns, view reply and outbound messages, and send test outbound messages
* Set new keywords and invalid keyword responses for dedicated mobile codes
* Provide different ways of messages: With Landing Page, with Form Landing Page; With External Links and with Reply's messages. 
* Use templates that support multiple SMS use cases for your SMS campaigns

**SMS Messages**
After named the campaign and choose the type of send there is a box to insert the message that will be sent on the campaign. When setting up SMS messages, you will have a counter with a limit of 160 characters. This is an estimation due to the fact that maybe the campaign have replace fields being use that will have a variation of the number of characters (name, surname,...). 

The interface presents four pieces of information regarding the size of the SMS message being constructed. Are they:

Length: The total character size the message currently has;

Parts:The number of parts into which the original message will be decomposed, since the maximum size for a single message has been exceeded.
Important to note that each part will be sent and will be charged as a normal SMS;

Per part: Number of characters allowed in a single part of the message;

Remaining: Number of characters available in the current part before a new part needs to be created.

The default size of an SMS message is 160 characters, but when the message becomes multi-part, the size of each part decreases to 153 characters As some characters are needed to *glue* between messages. The *glue* is responsible for regrouping the parts of the message that arrive on the cell phoneSo that the user receives the message in a single part, containing all the text originally sent

The size of 160 characters decreases to 70 characters when using characters that do not exist in the basic set (7-bit). In this case, when we expand the character set (Unicode), each character takes up more space to be represented. This reduces the amount of characters available in a message. Therefore, the size of parts in a multi-part message is 67 characters. An example of a character that generates character Set switching is *á* (a with an acute accent).

_**Adding**_

**External Links**
The use of SMS as an interaction channel by embedding a URL in the content of an SMS that will redirect the recipient to a hot site to obtain extended and even personalized information. Through the [[EXTERNAL_LINK/ID]] field, it is possible to specify the external URL that will be called, as well as customize its parameters with all the information Available in the registration of each contact, in addition to the default parameter that uniquely identifies each recipient (ID).

**Landing Page**
The use of SMS as an interaction channel by embedding a URL that opens a Landing Page created on the Ermes Pro generating the inclusion of a short link in the format [[SHORT_LINK/ID]]. This will be replaced by the link that will allow the recipient to access the Landing Page. Each recipient will be uniquely identified when accessing The Landing Page, thus allowing to measure the result of a campaign, in terms of access to the web page, as well as the recipients interaction with it.


_**Customization fields**_
 
Customization fields are enclosed in double braces, such as: [[FIRST_NAME]] .It is possible for each message to be personalized for each recipient individually. For this it is necessary to include the desired contact register field in the message text. In the example given above, each recipient will receive your message with their first name in place of [[FIRST_NAME]] .

_**Text templates**_

Provides the selection of previously registered message texts.

_**Recipients**_
Must select a previously group create with the contacts. The selected group will be the list that the system will get each contact phone number to send the respective text message. 

_**Scheduling**_
There are two options of schedule:
1. Schedule To: insert the date and time that the message will be scheduled already.
2. Decide Later: the campaign will be saved without a schedule to be sent and then is possible on campaign's action to choose to send now or edit and set a date and time. 

After save the campaign SMS message it will be listed on the main campaigns SMS page with the data of creation, name and with option on actions column. Is it possible on the actions:
* View: See the details of camping creation after it be sent.
* Edit: Edit the campaign data if it was not send yet.
* Report: See all send details per user if the campaign were already sent.
* Clone a campaign: To clone the campaign and edit just parts of information that need to be replaced in order to be quicker to create similar campaigns.

