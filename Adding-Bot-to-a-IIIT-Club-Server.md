## Adding the bot

1. Make a pull request to the server by ediing the `bot/server_config.ini` file
   as per your server requirements. (configurations are detailed below)

1. Create a new role for the bot, which satisfies the criterions as given in the next section.

1. **After** your PR is merged, navigate to the [this URL](https://discord.com/api/oauth2/authorize?client_id=843107899944861706&permissions=469764096&redirect_uri=https%3A%2F%2Fdiscord-cas.eastus.cloudapp.azure.com%2Fbot&response_type=code&scope=bot%20identify) to authenticate the bot and add it to your server. Note that you must have "Manage Server" permission on this server. (If you're new to Discord roles, read the FAQ:
[link](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101))

1. One of the admins will then merge your pull request allowing the bot to work on your server.

### Notes

1. `.verify` might not work for server-admins. That indicates your role setup does not follow the criterions below.
1. We recommend that you create a new channel (like #server-help) where all your users can run the `.verify` command. 

If at any point you face any difficulty, please raise a new issue in this GitHub
repository.

### Regarding the bot role

You can create a new "Bot" role in your server, and give it to our bot. This role should satisfy the following criterions:

1. The bot will only be able to give the user the role A if the bot's topmost role is above role A.
1. To change nickname for a user, the user's highest role should be lower than the bot's highest role.
1. The bot should have read access to the channel to read `.verify` commands
1. The bot should have write access to the channel to give feedback on verification (Success/Failure).

(If you're new to Discord roles, read the FAQ: [link](https://support.discord.com/hc/en-us/articles/214836687-Role-Management-101))

## Configuration parameters

The following configuration are possible through `bot/server_config.ini`:

1. `setrealname`: set member nickname (post verification) equal to their real
   name (obtained from CAS).
1. `grantroles`: a comma-separated list of roles you'd like to assign to the
   member post-verification. If the roles do not exist in the server, they'll
   be created automatically.
1. `serverid`: ID of the Discord server. See [Discord
   FAQ](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).
   (In Discord lingo, a server is known as a guild.)
1. `deleteroles`: a comma-separated list of roles you'd like to remove from the
   member post-verification. For example, if new users get the `unverified` role
   on joining your server, you can set `deleteroles=unverified`.

`deleteroles`, `setrealname` are optional. If you don't specify a value for them, it's picked up from the `[DEFAULT]` section at the top.

**Example usage:** 

```
[Chess Club]
serverid=724827932778037370
setrealname=yes
grantroles=Verified,IIIT
```