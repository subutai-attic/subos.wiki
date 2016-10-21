#### Update
`update <rh|container> [options]` - update Subutai container or host

Options:

    --check, -c check if update is available but do not install 

Examples:

    subutai update container1
    subutai update rh -c

Description:

Update operation can be divided into two different types: container update and host update.  
Container update simply performs apt-get `update` and `upgrade` inside target container without any extra commands. Since SS Management is just another container, Subutai update command works fine with management too.  
Second type of update, host update, checks Subutai repository and compares available snap packages with currently installed in system and, if newer version found, downloads and installs it. Please note, system security policy requires that such commands should be performed by superuser manually, otherwise application's attempt to update itself will be blocked.    