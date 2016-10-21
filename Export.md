#### Export
`export [options] <container>` - export Subutai container

Options:

    --version, -v <string version>	    template version
    --size, -s <string size>	        template preferred size ("tiny", "small", "medium", "large", "huge")

Examples:

    subutai export container1
    subutai export -v 1.0.1-beta -s medium container2

Description:

Export prepares template archive located at `/mnt/lib/lxc/tmpdir/` path which can be moved to another Subutai peer and deployed as ready-to-use template or uploaded to Subutai template global repository to make it widely available.  
Export consist of two steps: container promotion to template (see "promote" command) and template packing to archive.  
Options which possibly may be passed to export operation, intends to write custom config values to template metadata to provide additional information about template: preferred size will be used by SS Management to build environment from this template, version may be specified in import command to use certain version of template.