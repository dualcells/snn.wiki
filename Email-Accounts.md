# Email Accounts `sys_email_account`

## Requirements

- A Gmail account with IMAP access enabled,
- An app password for the account, and
- Have read [Create an email account](https://docs.servicenow.com/bundle/washingtondc-platform-administration/page/administer/notification/task/t_ConfigureAnEmailAccount.html)

## Objective

To send and receive email through a ServiceNow personal development instance (PDI).

### Steps

1. Enable IMAP access,
    1. Login to the gmail account,
    1. Navigate to Settings > Forwarding and POP/IMAP
    1. Select *Enable IMAP*
    1. Click *Save Changes*
1. Create an [app password](https://support.google.com/accounts/answer/185833?hl=en)
1. Navigate to **All** > **System Mailboxes** > **Administration** > **Email Properties**,
1. Check the boxes adjacent to *Email sending enabled* and *Email receiving enabled*,
1. Click Save
1. Navigate to **All** > **System Mailboxes** > **Administration** > **Email Accounts**,
1. Click New,
    1. Name = Gmail IMAP
    1. Type = IMAP
    1. Authentication = Password
    1. Server = imap.gmail.com
    1. User name = `your gmail address`
    1. Password = `app password`
    1. Connection Security = SSL/TLS
    1. Port = 993
1. Save the record,
1. Click Test Connection,
    1. If succesful, set *Active* to true and save the record.
1. Navigate to **All** > **System Mailboxes** > **Administration** > **Email Accounts**,
1. Click New,
    1. Name = Gmail SMTP
    1. Type = SMTP
    1. Authentication = Password
    1. Server = smtp.gmail.com
    1. Email user label = `a text string of your choice`
    1. User name = `your gmail address`
    1. Password = `app password`
    1. Connection Security = STARTTLS
    1. Port = 587
1. Save the record,
1. Click Test Connection,
    1. If succesful, set *Active* to true and save the record.

> [!WARNING]
>
> 1. Update existing *send-ready* `sys_email` records to *send-ignored* to save on the non-deliverable reports to *example.com*
> 1. Deactivate users where their email address contains *example.com* because the on-call schedules will trigger notifications.
>
> ``` javascript
> var users = new GlideRecord('sys_user');
> users.addQuery('email', 'ENDSWITH', 'example.com');
> users.setValue('active', false);
> users.updateMultiple();
> ```
