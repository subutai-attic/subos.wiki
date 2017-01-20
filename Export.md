#### Export
`export [options] <container>` - exports a Subutai container

Options:

    --version, -v <string version>	template version
    --size, -s <string size>		template preferred size ("tiny", "small", "medium", "large", "huge")
    --token, -t <token>				sets the user token for uploading template to Kurjun server
    --private, -p 					flag sets the private option for template on Kurjun server

Examples:

    subutai export container1
    subutai export -v 1.0.1-beta -s medium container2
    subutai export c1 -t 637b4cb391f0189adfe77ab4b3b4a85730a6f0af13b3751c491b2665d3118770 -p
    subutai export c2 -t 637b4cb391f0189adfe77ab4b3b4a85730a6f0af13b3751c491b2665d3118770

Description:

The export sub command prepares an archive from a template in the `/mnt/lib/lxc/tmpdir/` path. This archive can be moved to another Subutai peer and deployed as ready-to-use template or uploaded to Subutai's global template repository to make it widely available for others to use.

Export consist of two steps if the target is a container: container promotion to template (see "promote" command) and packing the template into the archive. If already a template just the packing of the archive takes place.

Configuration values for template metadata parameters can be overridden on export, like the recommended container size when the template is cloned using -s option. The template's version can also specified on export so the import command can use it to request specific versions. 
