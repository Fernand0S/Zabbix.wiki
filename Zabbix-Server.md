**Instalando Zabbix-Server**

1. Realize a instalação do pacote epel-release com o comando abaixo;
`yum install epel-release `

2. Realize a execução do Script de Instalação do Zabbix-Server, para executar realize o comando abaixo exemplo; 
`chmod a+x instala-zabbix-server.sh`
2.1 Esta etapa ele irá adicionar o repositório do zabbix-server, instalar e configurar. 

Atenção: Está linha de comando: `sed -i 's/Server=127.0.0.1/Server=zabbix.server/' /etc/zabbix/zabbix_agentd.conf` deverá ser modificada apenas a informação do "zabbix-server" para o endereço ip do seu servidor. 

**Instalando MariaDB**

1. Execute a instalação do mariadb com o seguinte comando: `yum install mariadb-libs` `mariadb` `mariadb-server`, estes são os pacotes essenciais para seu SGBD. 

2. Inicialize o serviço do MariaDB: `systemctl start mariadb`
2.1 Habilite o serviço do MariaDB:  `systemctl enable mariadb`

3. Execute o comando para abrir seu SGBD `mysql -u root -p` pressione ENTER. 
3.1 Realize a criação do banco de dados com o comando: `CREATE DATABASE nome.do.banco.zabbix;`
3.2 Execute o comando: `GRANT ALL PRIVILEGES on zabbix_db.*TO 'zabbix'@'%'  IDENTIFIED BY 'informe.uma.senha' WITH GRANT OPTION;`
3.3 Execute o comando: `flush privileges;`
3.4 Execute o comando `exit` 
3.5 Execute o comando: `zcat /usr/share/doc/zabbix-server-mysql-4.0.12/create.sql.gz | mysql -D nome.do.banco.zabbix -uzabbix -p informe.a.senha.criada.anteriormente`

**Instalando Grafana**

4. Crie um arquivo com o comando: ` vim /etc/yum.repos.d/grafana.repo`
4.1 Execute o comando para instalar o grafana: `yum install grafana`
4.2 Execute o comando para inicializar o grafana-server: `systemclt start grafana-server`
4.3 Execute o comando para habilitar o grafana-server: `systemclt enable grafana-server`
4.4 Execute o comando para instalar o plugin zabbix no grafana: `grafana-cli plugins install alexanderzobnin-zabbix-app`

**Instalando Apache**

5. Execute o comando para instalar o apache: `yum install httpd`
5. Execute o comando para habilitar o apache: `systemctl enable httpd`
5. Execute o comando para inicializar o apache: `systemctl start httpd`