## Hosting the webportal

1. First you need to host the webportal. The webportal does four things:
    1. Authenticates you against a CAS portal (feel free to change this to SAML, OAuth2, or whatever your organisation prefers to use).
    1. Authenticates you against Discord OAuth2.
    1. Stores this data in MongoDB.
    1. Checks if the server is allowed in the server_config.ini

Change /portal/utils/config.js and host it. You may need to change the source code corresponding to your organisations CAS attributes.

1. Hosting the bot:
    1. The bot should have access to the MongoDB database that the webportal stores entries in.
    
Change the config parameters and host like you would host a normal discord bot.

The only difference here is that we are not making available our Discord bot instance as well as the server instance for public use.