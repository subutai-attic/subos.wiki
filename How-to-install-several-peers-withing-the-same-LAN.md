By default auto discovery mechanism based on SSDP looking for any available peer in the LAN. It takes Management host address from the first received response. But if withing the same LAN installed several Management host some collisions could appear. 

There are some filters that can be applied to avoid such collisions: 

- You can manually set IP address of the Management server:
 
  Create Subutai agent configuration file to replace default values:
  `/var/lib/apps/subutai/current/agent.gcfg`

  ```
	[management]
	host = 192.168.1.2

	[influxdb]
	server = 192.168.1.2
  ```

- You can set fingerprint of the desired Management server: 
  Create Subutai agent configuration file to replace default values:
  `/var/lib/apps/subutai/current/agent.gcfg`

  ```
	[management]
	fingerprint = CB7C8A7B567FB2C2ACC2873B04FAC2E9CC21424A
  ```
