## Create a trusted TLS Certificate

### Install Certbot

```bash
sudo apt update
sudo apt install certbot dnsutils -y

```

### Init

```bash
zone="learn-kubernetes.com"
rg="rg-dns-learn-kubernetes"
subscriptionId="4bf83030-fffb-4e17-8ec3-faacdf8634e5"

read -p "Enter subdomain: " subdomain

domain="$subdomain.$zone"


```

#### Azure Cli

```bash
curl -fsSL 'https://azurecliprod.blob.core.windows.net/$root/deb_install.sh' | sudo bash

```

#### Azure login

```bash
az login --use-device-code

```

### Create the cert

#### Create folder

```bash
rm -f certtemp
mkdir certtemp
cd certtemp

```

#### Request the cert

```bash
sudo certbot certonly \
  --manual \
  --preferred-challenges dns \
  -d "$domain"

```

- Other terminal (Init again)


#### Create TXT Record

##### Input 
```bash
read -p "Enter challenge value: " challenge
read -p "Enter Full record: " fullrecord

fullrecord="${fullrecord%.}"
zone="learn-kubernetes.com"
recordset="${fullrecord%.$zone}"


```

##### Create the Record

```bash

read -p "Enter challenge value: " challenge
read -p "Enter Full record: " fullrecord

fullrecord="${fullrecord%.}"
zone="learn-kubernetes.com"
recordset="${fullrecord%.$zone}"


az network dns record-set txt add-record \
  --subscription "4bf83030-fffb-4e17-8ec3-faacdf8634e5" \
  --resource-group "rg-dns-learn-kubernetes" \
  --zone-name "$zone" \
  --record-set-name "$recordset" \
  --value="$challenge"

```

##### Verify the TXT Record

```bash
dig @1.1.1.1 "$fullrecord" TXT +short | tr -d '"'
echo $challenge

```

- Complete the Creation in the first terminal

#### Get the files locally

```bash
sudo cp "/etc/letsencrypt/live/$domain/fullchain.pem" ./tls.crt
sudo cp "/etc/letsencrypt/live/$domain/privkey.pem" ./tls.key

sudo chown "$USER:$(id -gn)" tls.crt tls.key

chmod 644 tls.crt
chmod 600 tls.key

```

#### Check the public cert

```bash
openssl x509 -in tls.crt -noout -subject -dates -issuer

```

#### Remove TXT record

```bash
az network dns record-set txt remove-record \
  --subscription "4bf83030-fffb-4e17-8ec3-faacdf8634e5" \
  --resource-group "rg-dns-learn-kubernetes" \
  --zone-name "$zone" \
  --record-set-name "$recordset" \
  --value="$challenge"
  
```

