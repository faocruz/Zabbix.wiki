
I - Zabbix Versão 7.0 Debian 12(Bookworm), Database Mysql, Apache
Instalando repositório

wget https://repo.zabbix.com/zabbix/7.0/debian/...
dpkg -i zabbix-release_7.0-2+debian12_all.deb
apt update


II - Instalando Zabbix server, frontend, agent
apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent

III - Criando Database inicial
mysql -uroot -p
password
mysql# create database zabbix character set utf8mb4 collate utf8mb4_bin;
mysql# create user zabbix@localhost identified by 'password';
mysql# grant all privileges on zabbix.* to zabbix@localhost;
mysql# set global log_bin_trust_function_creators = 1;
mysql# quit;

IV - Importando o Schema inicial do Database Zabbix
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix

V - Desative log_bin_trust_function_creators opção após importar o esquema do banco de dados.
mysql -uroot -p
password
mysql# set global log_bin_trust_function_creators = 0;
mysql# quit;


VI - Configurando usuário/senha do Database
Edit file /etc/zabbix/zabbix_server.conf

DBuser=XXXX
DBPassword=XXXX

VII - restart do zabbix-server, zabbix-agent 
systemctl restart zabbix-server zabbix-agent apache2
systemctl enable zabbix-server zabbix-agent apache2


Os comandos para instalação do Zabbix 7.0 foram retirados do site oficial do zabbix https://www.zabbix.com/download