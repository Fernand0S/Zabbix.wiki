Este documento visa realizar a instalação do Zabbix-Server, Zabbix-Agent, MariaDB e Grafana. 

1. Realize a instalação do pacote epel-release com o comando abaixo;
`yum install epel-release `

2. Realize a execução do Script de Instalação do Zabbix-Server, para executar realize o comando abaixo exemplo; 
`chmod a+x instala-zabbix-server.sh`
2.1 Esta etapa ele irá adicionar o repositório do zabbix-server, instalar e configurar. 

Atenção: Está linha de comando: `sed -i 's/Server=127.0.0.1/Server=zabbix.server/' /etc/zabbix/zabbix_agentd.conf` deverá ser modificada apenas a informação do "zabbix-server" para o endereço ip do seu servidor. 

