# MEMBUAT VM DI IDCH
### Websitenya : www.idcloudhost.com

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/1.png)

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/2.png)

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/3.png)

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/4.png)

# Install Ansible Terlebih Dahulu

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/5.png)

### sudo apt install ansible

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/6.png)

### ansible --version

# Membuat Direktori Untuk Menyimpan File Ansible

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/7.png)

### saya akan buat direktori bernama ansibleku

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/7.png)

# Membuat SSH-KEYGEN Supaya Login Tanpa Password

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/8.png)

### Copy isi dari id_rsa.pub dan pastekan di authorized_keys

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/11.png)

### Kemudian copy id_rsa dan buat file .pem pada local Server/ansibleku

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/12.png)

### Save Dan Exit

### Kemudian Coba Login

### chmod 400 angga.pem

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/14.png)

# Membuat FILE Inventory Ansible

![](https://github.com/Angga6699/Week-3-Stage-2-Day-1-Dan-Day-2/blob/main/15.png)

### [monitoring]
### 103.55.37.187 ansible_user=monitor

