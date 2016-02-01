Get the keys and x-server adresse by running:

xauth list|grep `uname -n`
echo $DISPLAY

And the xauth keys and set DISPLAY using the commands

xauth add $DISPLAY . hexkey
export DISPLAY=localhost:10.0