### Global data model

**Mail messages**

Mail messages are organized and stored in mailboxes.

For mail messages, this project uses Python standard library `email` classes, like `MIMEText` or `MIMEMultipart`. Some fields are added to messages for the following informations : source UID, status (read or unread), action on target (add, delete)

Some mail storages provide access directly to the RFC822 / RFC2822 format that is implemented by the Python library :
 - Maildir
 - Mbox
 - Thunderbird (derived from Mbox)
 - IMAP4

All other mail storages have a mapping function from their internal format to this common format, in both directions when available.

**Mailboxes**

Mailboxes are organized in a hierarchy of folders. The Python standard library doesn't provide this abstraction, so this project has defined one. 

The folders of mailboxes are stored as :
 - File system folders : Maildir, Mbox. 
 - Inside a big file : Lotus Notes, Office Outlook
 - On a server : IMAP4, Office.com (to be checked)

Standard `Mailbox` object uses a path as a file system path to a mail container that does not have subfolders (some children implement subfolder access methods)

Other local mailboxes have 2 paths :
 - Path to the mailbox file
 - Mail folder or label inside the mailbox file

IMAP mailboxes have :
 - Connection properties to connect to IMAP server
 - Mail folder or label inside the mailbox

In this project, the path in standard `Mailbox` will be used as the path to the mailbox file, and will be formatted as an URL for IMAP. See <http://xml.resource.org/public/rfc/html/rfc2192.html>  
Example: imap://example.com:port/imap-options

Mail folder inside the mailbox storage wil be passed as a second argument, and will start with `/`. It will always be converted to UTF-8.

### Processing model

All processing is done sequentially :
 - The source is open
 - Folders are read one after the other
 - Mails in the current folder are read one after the other
 - Transformations on folder and mail are applied one after the other
 - The resulting mail is written to the target in its associated folder

You can define a callback for each source folder and for each source mail.
