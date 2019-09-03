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