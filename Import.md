#### Import
`import	[options] <template>` - import Subutai template

Options:

    --torrent	                     use BitTorrent for downloading (experimental)
    --version, -v <string version>	 template version
    --token, -t <string token>	     token to access private templates in global repository

Examples:

    subutai import master
    subutai import -v 4.0.2-dev management

Description:

Import command deploys Subutai template on server. Import algorithm works with both: global template repository and local directory to provide more flexibility in work with official and custom templates. Official templates in global repository has higher priority for import operation than custom artifacts.  
If Subutai server working without Internet access or it is not possible to upload custom template to repository, filesystem path `/mnt/lib/lxc/tmpdir/` should be used as local repository; import checks this directory if requested template or repository itself is not available.  
Also, import binding is responsible for security matters of underlying operations. Besides using strict SSL connection check between Subutai and server, each template in global repository has it's own MD5 hash sum signed with author's GPG key. Import executes different integrity and authenticity checks of template transparent to the user to protect system from all possible risks related to data transfer over the network.  
Template version may be specified as option `-v` to import command. By default import retrieves latest available template from repository.  
Repository supports public, shared and private type of files. Import without specifying repository secure token has access only to public templates.  

`subutai import management` is a special operation which differs from import of another templates. Besides usual template deployment, "import management" demotes template, starts container, transforms host network, forwards few host ports, etc.

!!! Link to doc with detailed import explanation !!!   