# TLS certificates

You can [upload custom TLS certificates or request Let's Encrypt ones](https://docs.nethserver.org/projects/ns8/en/latest/certificates.html).

Certificates are available from `Settings` page, click on `TLS certificates` card.

You can request a certificate for the server FQDN.
Click on the `Request certificate` button and compile the form:
![Screenshot from 2023-11-16 16-48-13](https://github.com/NethServer/ns8-docs/assets/804596/1b698e35-80ef-4d96-8261-895984119384)

After a while, the certificate is created: just reload (CTRL+R) the cluster-admin page to use the new certificate.

# Smarthost

The [SMTP smarthost](https://docs.nethserver.org/projects/ns8/en/latest/modules.html#smtp-smarthost) can be used by modules to send mail.

Configuration:

 
![Screenshot from 2023-11-16 16-55-41](https://github.com/NethServer/ns8-docs/assets/804596/e0bc398f-135a-42f3-8e6f-f744b2a2e38e)


:warning: It's not still integrated with the mail server module.

# Clone and move

You can [clone and move applications](https://docs.nethserver.org/projects/ns8/en/latest/modules.html#clone-and-move-applications).

The clone feature can be used to test changes on the application configuration.
After cloning an application, if the application is reachable using a domain, make sure to change the HTTP route and/or create a new DNS record.

# OS updates

[Operating system updates](https://docs.nethserver.org/projects/ns8/en/latest/os_updates.html) are not currently managed by NS8.

On Rocky Linux, `baseos` and `appstream` DNF repositories are redirect to `mirrorlist.nethserver.org`: see `/etc/yum.repos.d/nethserver.repo` file. In the future we will provide stable mirrors.

# NethServer 7 migration

[Migration](https://docs.nethserver.org/projects/ns8/en/latest/migration.html) is in beta phase. Currently only NethVoice module is not supported.

# Quiz

- Does Rocky Linux updates RPMs during the night?

# Q&A

:question: :question: :question: Questions? :question: :question: :question: 