# TLS certificates

You can [upload custom TLS certificates or request Let's Encrypt ones](https://ns8.nethserver.org/en/main/certificates.html).

Certificates are available from `Settings` page, click on `TLS certificates` card.

You can request a certificate for the server FQDN.
Click on the `Request certificate` button and compile the form:
![Screenshot from 2023-11-16 16-48-13](https://github.com/NethServer/ns8-docs/assets/804596/1b698e35-80ef-4d96-8261-895984119384)

After a while, the certificate is created: just reload (CTRL+R) the cluster-admin page to use the new certificate.

# Smarthost

The [SMTP smarthost](https://ns8.nethserver.org/en/main/modules.html#smtp-smarthost) can be used by modules to send mail.

Configuration:

 
![Screenshot from 2023-11-16 16-55-41](https://github.com/NethServer/ns8-docs/assets/804596/e0bc398f-135a-42f3-8e6f-f744b2a2e38e)


:warning: It's not still integrated with the mail server module.

# Clone and move

Clonare/Traslocare un'applicazione

- Test moduli con il clone

# OS updates

Aggiornamento OS (Rocky Linux)

- Al momento manuale, policy da decidere per la stable

# NethServer 7 migration

Scenari d'uso e differenze con NS7 - Migrazione

- Stato del tool di migrazione

# Quiz

- Does Rocky Linux updates RPMs during the night?

# Q&A

:question: :question: :question: Questions? :question: :question: :question: 