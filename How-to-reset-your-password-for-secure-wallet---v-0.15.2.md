### 1. Delete old Key file
In your node folder you will find a directory named "keystore". Go into that folder and delete all the files.

### 2. Create a new Key file. (You need to be in the node's working directory where your configuration file is "config.toml")
update or create an account

Usage:<br />
>  olclient account add [flags]<br />

Flags:<br />
>       --chain string          Specify the chain (default "OneLedger")<br />
>       -h, --help              help for add<br />
>       --name string           Account Name<br />
>       --password string       password to access secure wallet<br />
>       --privkey bytesBase64   Specify a base64 private key<br />
>       --pubkey bytesBase64    Specify a base64 public key<br />

Global Flags:<br />
>      --root string   Set root directory (default "./")

### 3. Example of Creating a new Key file:

> $>olclient account add --password NEWPASSWORD --privkey XXXXXX --pubkey XXXXXX --name YOURNAME

### 4. You should see under "keystore" folder a new file was created. Should look something like this:
> OL_2020-10-15T10:19:43.607177297EDT_0lt36976ea8b19cff97ddbe286511a690dbcbfbb3ab