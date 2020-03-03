# Setting Up BulletBot's 'Startup Status Report'

The installers have a feature where if BulletBot is running in the background with auto-start, it has the capability to send a report via postfix/sendmail on BulletBot's startup status. The report lists whether or not BulletBot was successfully started, the exit status codes of essential services, and the startup logs of three services that can be used/helpful in identifying errors in BulletBot's startup.

Here is an example of what the status report might look like:

```txt
From: root
To: [email@example.com]
Subject: BulletBot Startup Status Reports

Successfully started bulletbot.service

Service exit status codes:
    mongod.service status: active
    bulletbot.service status: active

-------- mongod.service startup logs --------
[startup logs]
-------- End of mongod.service startup logs --------

-------- bulletbot.service startup logs --------
[startup logs]
-------- End of bulletbot.service startup logs --------

-------- bullet-mongo-start.service startup log --------
[startup logs]
-------- End of bullet-mongo-start.service startup log --------
```

## Setting up the feature **(EDIT)**

## Important Note Before Continuing

This feature is only available in release [v1.2.10](https://github.com/CodeBullet-Community/BulletBot/releases/tag/v1.2.10) and [later](https://github.com/CodeBullet-Community/BulletBot/releases). 

# Configuring Auto-Restart

The configuration file for `bullet-mongo-start.sh` is located in `bullet-mongo-start.conf`. This config file contains two variables

1. Change working directory: `cd /home/bulletbot/installers/Linux_Universal/auto-restart/`
2. Copy the config file with a new extension: `sudo cp bullet-monog-start.conf bullet-monog-start.local`
3. Change the ownership of the new file: `sudo chown bulletbot:bulletbot *`
4. Open the newly created file with your favorite editor: `sudo vim bullet-mongo-start.local`
5. Uncomment the two variables in the file: `_SEND_STATUS` and `_MAIL_TO`
6. Replace `email1@example.com, email2@example.com`, located in `_MAIL_TO`, with the email addresses you want the status reports sent to
    * You may add more than one email to this variable, but they must be separated with a comma, like the example emails above.
7. Save and exit the file

![Picture?](media/Picture?)

Note: Any and all modifications to the config file should always be done to `bullet-mongo-start.local`, as `bullet-mongo-start.conf` is overwritten every time you download/update BulletBot.

# Setting Up Postfix

After setting up/configuring the installers to use the feature, it's time to install Postfix, which is what we use to send the report through. In This guide, we'll be explaining how to set Postfix up using an existing gmail account. If you prefer not to do it this way, you may go online and find another method in settings up Postfix. 

We will also install mailutils/mailx so that we can send a test email. Where necessary, we will install supplemental SASL libraries.

All commands beginning with # require root privileges.

## 1. Install Required Software

Debian, Ubuntu: `apt update && apt install postfix mailutils`

CentOS, RHEL: `yum -y install postfix cyrus-sasl-plain mailx`

When prompted for "General type of mail configuration," choose Internet Site.

When prompted for a "Mail name," choose a hostname to be used in mail headers as the origin of your emails. A fully-qualified domain name is preferred, but using your machine's simple hostname is OK. Regardless of what you enter here, your return address will appear to recipients as your Gmail address.

You may be prompted to set the "Root and postmaster mail recipient." Enter root, or another user who should receive mail subsystem notifications.

For any other prompts, you can choose the default values.

## 2. Configure Gmail Authentication

Create or modify a password file which will be used by Postfix to establish authentication with Gmail. In the authentication information below, replace username with your Gmail username and password with a gmail app password. If you do not have a gmail app password, follow [this guide](https://www.linode.com/docs/email/postfix/configure-postfix-to-send-mail-using-gmail-and-google-apps-on-debian-or-ubuntu/#generate-an-app-password-for-postfix)

The password file will reside in the Postfix configuration directory. The file can be named whatever you like, but the recommended filename is sasl_passwd.

1. Create or edit the password file using your favorite editor: `vim /etc/postfix/sasl_passwd`
2. Add the line: `[smtp.gmail.com]:587 username@gmail.com:password`
3. Save and close the file
4. Change permissions of the file: `chmod 600 /etc/postfix/sasl_passwd`

## 3. Configure Postfix

There are six parameters which must be set in the Postfix configuration file main.cf. The parameters are:

### Debian, Ubuntu

1. Open the main Postfix configuration file with your favorite editor: `sudo vim /etc/postfix/main.cf`
2. Add or modify the following values:

    ```conf
    relayhost = [smtp.gmail.com]:587
    smtp_sasl_auth_enable = yes
    smtp_sasl_security_options = noanonymous
    smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
    smtp_tls_security_level = encrypt
    smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
    ```

3. Save and close the file.

### CentOS, RHEL

1. Open the main Postfix configuration file with your favorite editor: `sudo vim /etc/postfix/main.cf`
2. Add or modify the following values:
    ```conf
    relayhost = [smtp.gmail.com]:587
    smtp_use_tls = yes
    smtp_sasl_auth_enable = yes
    smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
    smtp_tls_CAfile = /etc/ssl/certs/ca-bundle.crt
    smtp_sasl_security_options = noanonymous
    smtp_sasl_tls_security_options = noanonymous
    ```

3. Save and close the file.

## 4. Process Password File

Use postmap to compile and hash the contents of sasl_passwd. The results will be stored in your Postfix configuration directory in the file sasl_passwd.db.

`sudo postmap /etc/postfix/sasl_passwd`

## 5. Restart Postfix

Restart the Postfix service, putting your changes into effect.

`sudo systemctl restart postfix.service`

6. Enable "Less Secure Apps" In Gmail

By default, only the most secure sign-ins, such as logging in to Gmail on the web, are allowed for your Gmail account. To permit relay requests, log in to your Gmail account and turn on Allow less secure apps.

For more information, review the Google Support document "Allowing less secure apps to access your account."

## Extra; Postfix Setup Sources

I got all the information from different sources and whan tto ist them in case you want a little more indepth expmlantion of it or something

Sources:

* https://www.howtoforge.com/tutorial/configure-postfix-to-use-gmail-as-a-mail-relay/
* https://www.linode.com/docs/email/postfix/configure-postfix-to-send-mail-using-gmail-and-google-apps-on-debian-or-ubuntu/#generate-an-app-password-for-postfix
* https://kifarunix.com/configure-postfix-to-use-gmail-smtp-on-ubuntu-18-04/
* https://devops.ionos.com/tutorials/configure-a-postfix-relay-through-gmail-on-centos-7/
