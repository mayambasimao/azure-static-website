# Azure Static Website

## Objetivo 
Este projeto teve como  objetivo criar e publicar um website estatico utilizando o serviço Azure Storage Static Website sem recorrer a maquinas virtuais ou servidores web tradicionais. 

Além da publicação da aplicação, foram explorados conceitos de cloud, como armazendamento, DNS, HTTPS e deployment de aplicações

## Arquitetura 

### Recursos Azure
| Resource Group | organização dos recursos 
| Storage Account | Armazzenamento da aplicação 
| Static Website | Publicação do website 

## Tecnologias 
### Azure 

### Desenvolovimento
- HTML
- CSS3 

### Ferramentas 
- Visual Studio Code 
- Git
- Github 

## Passos 
### 1. Desenvolvimento 
Foi densevolvido um websote simples em HTML e CSS composto pelas seguintes paginas:
- index
- 404

### 2. Criação de Resource Group 
Foi criado um Resource Group(az-st-web-gp) que serve como um container logico para centrallizar/organizar os recursos no azure.

### 3. Criação de Storage Account 
Foi criado um Storage Account(Armazenameneto de blobs - mystwebaccount) com redundância LRS para alojar o website. 

### 4. Ativação de Static Website 
Ativada a funcionalidade Static Website na conta de armazenamento e definidos: 
- index.html 
- 404.html  

O azure cria autmaticamente o container $web e as configurações padrões de HTTPS e DNS.

### 5. Deploy 
Os ficheiros do website foram carregados para o container $web. Após o upload, o website fiicou acessivel através do website gerado automaticamnete pelo Azure  


