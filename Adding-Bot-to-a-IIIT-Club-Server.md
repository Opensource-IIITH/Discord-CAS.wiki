## Adding the bot

1. Make a pull request to the server by editing the `bot/server_config.ini` file
   per your server requirements. (configurations are available [here](https://github.com/Groverkss/Discord-CAS/wiki/Discord-Server-configuration-paramters))

1. Create a new role for the bot, which satisfies the criteria given in the next section.

1. **After** your PR is merged, navigate to the [this URL](https://discord.com/api/oauth2/authorize?client_id=843107899944861706&permissions=469764096&redirect_uri=https%3A%2F%2Fdiscord-cas.eastus.cloudapp.azure.com%2Fbot&response_type=code&scope=bot%20identify) to invite the bot and add it to your server. Note that you must have "Manage Server" permission on this server. (If you're new to Discord roles, read the FAQ:
[link](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101))

### Notes

1. `.verify` might not work for server-admins. That indicates your role setup does not follow the criteria below.

If at any point you face any difficulty, please raise a new issue in this GitHub
repository.

### Regarding the bot role

You can create a new "Bot" role in your server and give it to our bot. This role should satisfy the following criteria:

1. The bot will only give the user role A if the bot's topmost role is above role A.
1. To change the nickname for a user, the user's highest role should be lower than the bot's highest role.
1. The bot should have read access to the channel to read `.verify` commands
1. The bot should have write access to the channel to give feedback on verification (Success/Failure).

(If you're new to Discord roles, read the FAQ: [link](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101))