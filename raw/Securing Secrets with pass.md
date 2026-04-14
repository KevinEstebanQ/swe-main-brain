[[DevSecOps]]

## install pass
```
sudo apt update sudo 
apt install -y pass
```
## generate gpg key
```
gpg --full-generate-key
```

## get gpg key id
```
gpg --list-secret-keys --keyid-format LONG | grep sec
```

## init pass with gpg key id
```
pass init {paste your gpg key here}

```

## Create new secrets
```
pass insert IBM_CLOUD_API_KEY
```

## Show them secrets
1. will need the passphrase given in gpg key genneration
```
pass show IBM_CLOUD_API_KEY

```