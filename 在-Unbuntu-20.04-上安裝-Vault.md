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
