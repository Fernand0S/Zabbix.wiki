**Instalando Grafana**

4. Crie um arquivo com o comando: ` vim /etc/yum.repos.d/grafana.repo`
4.1 Execute o comando para instalar o grafana: `yum install grafana`
4.2 Execute o comando para inicializar o grafana-server: `systemclt start grafana-server`
4.3 Execute o comando para habilitar o grafana-server: `systemclt enable grafana-server`
4.4 Execute o comando para instalar o plugin zabbix no grafana: `grafana-cli plugins install alexanderzobnin-zabbix-app`
