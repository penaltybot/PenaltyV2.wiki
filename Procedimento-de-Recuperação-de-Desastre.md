# Procedimento de Recuperação de Desastre

## Requisitos
- Acesso à [Google Drive](https://drive.google.com/drive/folders/1eFYJqF99yr7Bzvf1ULuui2_nP7jLhWPS) do Penalty
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

## Notas
### O browser Firefox da VM está preparado para abrir as 3 tabs necessárias para fazer qualquer tipo de manutenção dos serviços. Estas são:
#### - Portainer: permite gerir os containers docker a correr na VM;<br/>![](https://i.imgur.com/OeuYams.png)<br/>
#### - phpMyAdmin: permite gerir a base de dados a correr na vm;<br/>![](https://i.imgur.com/fXdu0rF.png)<br/>
#### - Google Drive (na pasta PenaltyDB): permite o download dos backups da base de dados do Penalty para o último mês.<br/>![](https://i.imgur.com/IjxkCZq.png)<br/>

## Procedimento

### 1. Importar VM -> [VirtualBox]
#### 1.1 Aceder à Google Drive do Penalty e transferir a VM localizada na pasta "DisasterRecovery";<br/>![](https://i.imgur.com/Jr8kVHC.png)<br/>
#### 1.2 Importar VM;<br/>![](https://i.imgur.com/fWe2nYQ.png)<br/>
#### 1.3 Definir adaptador virtual "Bridged Adapter";<br/>![](https://i.imgur.com/yDUXZh8.png)<br/>
#### 1.4 Iniciar VM.<br/>![](https://i.imgur.com/TfsAqCx.png)<br/>

### 2. Port Forwarding -> [WebUI do Router]
#### Permitir o acesso directo ao porto '8081' da VM através de port forwarding. Um guia genérico de como fazer port forwarding pode ser consultado [aqui](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide/).

### 3. Atualizar todos os containers -> [Portainer]
#### 3.1 Aceder à página do container;<br/>![](https://i.imgur.com/Lxbp7AN.png)<br/>
#### 3.2 Recriar container (fazendo enable da opção "Pull latest image").<br/>![](https://i.imgur.com/wtI9Whs.png)<br/>![](https://i.imgur.com/qVnAmi3.png)<br/>
#### É necessário realizar este procedimento para todos os containers excepto o "portainer". Serão despoletados e-mails de "Errors in job!".

### 4. Fazer restore da base de dados -> [phpMyAdmin]
#### 4.1 Transferir o último backup da base de dados e extraír o arquivo;<br/>![](https://i.imgur.com/rzYljtg.png)<br/>
#### 4.2 Importar o ficheiro ".sql" para a base de dados "PenaltyV2".<br/>![](https://i.imgur.com/JAbYxOJ.png)<br/>