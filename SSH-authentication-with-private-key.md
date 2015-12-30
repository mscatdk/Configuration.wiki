Create the SSH public and private key pair using the command on the client:

ssh-keygen -t rsa

Run the following command to append the key to the authorized_keys file on the server.

cat .ssh/id_rsa.pub | ssh userName@ServerIP 'cat >> .ssh/authorized_keys'