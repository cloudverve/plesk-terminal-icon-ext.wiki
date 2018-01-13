This document descriptions how to set up Shell in a Box in a Docker container for use with the [Terminal Icon](https://github.com/cloudverve/plesk-terminal-icon-ext) extension for Plesk.

We're going to use Nginx to proxy the HTTPS URL for simplicity and to allow Plesk to manage the SSL (TLS) certificate.

1. [Requirements](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#requirements)
2. [Add Shell in a Box Docker Container](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#add-shell-in-a-box-docker-container)
3. [Create Proxy Link](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#create-proxy-link)
4. [Install and Configure Extension](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#install-and-configure-terminal-icon-extension)
5. [Block HTTP Access](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#block-http-access)
6. [Install and Configure Terminal Icon Extension](https://github.com/cloudverve/plesk-terminal-icon-ext/wiki/_new#install-and-configure-terminal-icon-extension-1)

## Requirements

This plugin requires the [Docker extension for Plesk](https://www.plesk.com/extensions/docker/) (the free version is fine). If you do not already have it installed, download the extension or install via the Plesk Extensions admin menu.

## Add Shell in a Box Docker Container

I chose the [sspreitzer/shellinabox](https://hub.docker.com/r/sspreitzer/shellinabox/) image because it is convenient to use with Plesk (necessary options are exposed via environmental variables).

Pull the image and add a container as you normally would in Plesk's Docker interface. When prompted for container settings, configure accordingly:

- You may set the **Exposed Port** to any available port, or allow Plesk to assign one. _Make note of the port for later._
- The **SIAB_SERVICE** service must be set to the fully-qualified domain name of your server (recommended) or its IP address. Example: `/:SSH:plesk1.mydomain.com`
- (optional) By default, Shell in a Box has a white background with black test. If you prefer more traditional black background with white test, you can set the **SIAB_USERCSS** as follows:
```
Normal:+/etc/shellinabox/options-enabled/00_White-On-Black.css
```

The rest of the fields may be left as default.

[![Docker Container Settings](https://2lab.net/wp-content/uploads/2018/01/plesk-terminal-icon-ext-wiki-docker-settings-287x300.png)](https://2lab.net/wp-content/uploads/2018/01/plesk-terminal-icon-ext-wiki-docker-settings.png)

When finished with configuration, click **OK** and allow the container to be started. You can test if everything is working correctly by visiting the URL of your server with the exposed port from above:
```
http://<host_name_or_ip>:<exposed_port>
```

## Create Proxy Link

TODO

## Install and Configure Terminal Icon Extension

TODO

## Block HTTP Access

TODO

## Install and Configure Terminal Icon Extension

TODO