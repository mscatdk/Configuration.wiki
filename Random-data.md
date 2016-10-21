The rng-tools package can be installed as follows:
`apt-get install rng-tools`

Next open /etc/default/rng-tools...

`vi /etc/default/rng-tools`

... and add the line HRNGDEVI

Now start the rng-tools daemon:

`/etc/init.d/rng-tools start`