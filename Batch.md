#### Batch
`batch -json <json command>` - batch commands execution

Example: 

    subutai batch -json '[{"action": "clone", "args": ["master", "container1"]}, {"action": "clone", "args": ["master", "container2"]}]'

Description:

Batch binding provides a way to perform multiple Subutai commands passed in one JSON message. Initially, purpose of this command is internal SS <-> Agent communication, but still it may be performed manually. Response from batch command returns in JSON  with array elements separated for each command from request.  