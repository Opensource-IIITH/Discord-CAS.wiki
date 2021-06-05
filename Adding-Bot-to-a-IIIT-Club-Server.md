1. Make a pull request to the server by ediing the `bot/server_config.ini` file
   as per your server requirements. (configurations are detailed below)

1. Create a new role for the bot, which is *above* the roles of regular members
   (bot can only verify members lower in role than itself)

1. **After** your PR is merged, navigate to the [this URL](https://discord.com/api/oauth2/authorize?client_id=843107899944861706&permissions=469764096&redirect_uri=https%3A%2F%2Fdiscord-cas.eastus.cloudapp.azure.com%2Fbot&response_type=code&scope=bot%20identify) to authenticate the bot and add it to your server. Note that you must have "Manage Server" permission on this server. (If you're new to Discord roles, read the FAQ:
[link](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101))

1. One of the admins will then merge your pull request allowing the bot to work on your server.