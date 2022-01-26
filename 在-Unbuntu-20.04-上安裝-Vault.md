# [vault](https://www.vaultproject.io/docs)


## Step 1: [Install vault](https://www.vaultproject.io/docs/install#compiling-from-source)
#### Option 1: [Linux Package/Precompiled Binaries](https://learn.hashicorp.com/tutorials/vault/getting-started-install)
```shell=
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt-get update && sudo apt-get install vault
```

#### Option 2: Compiling from Source
```shell=
mkdir -p $GOPATH/src/github.com/hashicorp && cd $_
git clone https://github.com/hashicorp/vault.git
cd vault
make bootstrap
make dev
```

## Step 2: Check Vault version
```shell=
 vault --version
```

## Step 3:  [Start Vault Service](https://learn.hashicorp.com/tutorials/vault/getting-started-dev-server?in=vault/getting-started)
```shell=
vault server -dev
```
* Copy and run the export VAULT_ADDR ... command from the terminal output. This will configure the Vault client to talk to the dev server.
```shell=
export VAULT_ADDR='http://127.0.0.1:8200'
```
* save **Root Token** value displayed in the terminal output somewhere.

## Step 4: Login with token
Launch a new terminal session.
```shell=
vault login <token_value>
```

### Token authentication
Create a new token.
```shell=
vault token create
```
The token is created and the output describes this token a table of keys and values. This token is a child of the root token, and by default, it inherits the policies from its parent. Token is the core authentication method. You can use the generated token to login with Vault.

When a token is no longer needed it can be revoked.

Revoke the first token you created.
Create a new token.
```shell=
vault token revoke <token_value>
```


