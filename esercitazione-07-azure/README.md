\# Esercitazione 07 - Cloud Computing e Microsoft Azure



\## Obiettivo



Creare una macchina virtuale su Microsoft Azure,

connettersi tramite SSH e installare Docker.



\## 1. Configurazione Azure



\- Sottoscrizione: Azure for Students

\- Resource Group: sss2026-rg

\- Regione: Denmark East

\- Macchina virtuale: sss2026-vm

\- Dimensione: Standard\_B2s

\- Sistema operativo: Ubuntu 22.04 LTS

\- Utente amministratore: azureuser



\## 2. Accesso ad Azure CLI



az login

az account show --output table





\## 3. Creazione del Resource Group



az group create --name sss2026-rg --location denmarkeast





\## 4. Creazione della macchina virtuale



az vm create --resource-group sss2026-rg --name sss2026-vm --location denmarkeast --image Ubuntu2204 --size Standard\_B2s --admin-username azureuser --generate-ssh-keys --public-ip-sku Standard





\## 5. Connessione tramite SSH



ssh azureuser@<IP\_PUBBLICO>





La connessione alla macchina virtuale Ubuntu

è stata effettuata con successo.



\## 6. Installazione di Docker



sudo apt update

sudo apt install -y docker.io

sudo systemctl enable --now docker

sudo docker --version





\## 7. Verifica del funzionamento di Docker



sudo docker run hello-world





Risultato ottenuto:



Hello from Docker!



Docker è stato installato e verificato correttamente

sulla macchina virtuale Azure.



\## Conclusione



Tutti gli obiettivi dell'esercitazione sono stati

completati con successo:



\- Scelta del tier disponibile.

\- Creazione della macchina virtuale Azure.

\- Connessione tramite SSH.

\- Installazione e verifica di Docker.

