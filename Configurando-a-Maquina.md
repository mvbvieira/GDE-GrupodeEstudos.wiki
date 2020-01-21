**Ubuntu 18.04**

Primeiro vamos rodar os comandos para atualizar o nosso ubuntu:

`sudo apt update`

**Instalando o Git**

`sudo apt install git`

Paga configurar o seu nome, basta rodar o camando abaixo alterando para seu nome:

`git config --global user.name "Your Name"`

Agora vamos configurar o seu email. o mesmo utilizado no github, caso não tenha a conta, basta criar em [GitHub](https://github.com/)

git config --global user.email "youremail@domain.com"


**Instalando o RVM**

`gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`

Comecar o processo no Ubuntu

`sudo apt-get install software-properties-common`

1. Add the PPA and install the package

Open a terminal (Ctrl+Alt+T) and run:

sudo apt-add-repository -y ppa:rael-gc/rvm
sudo apt-get update
sudo apt-get install rvm

2. Change your terminal window

Now, in order to always load rvm, change the Gnome Terminal to always perform a login.

At terminal window, click Edit > Profile Preferences, click on Title and Command tab and check Run command as login shell.

Reinicie o ubuntu

Apõs iniciar instale o Ruby:

`rvm install ruby`


**Instalando o Postgres**

`sudo apt-get install postgresql postgresql-contrib`
