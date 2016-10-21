#### Config

`subutai config <container> [options]` - edit container config

Options:

    --operation, -o <add|del>	operation
    --key, -k <string key>	configuration key
    --value, -v <string value>	configuration value

Example:

    subutai config container1 -o add -k "user.key" -v "user.value"

Description:

Config binding allows read and write container's configuration file through command line.