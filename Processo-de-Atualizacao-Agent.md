1 sudo su
2 supervisorctl stop all
3 nano /etc/supervisort/conf.d/sdz-agent.conf
verificar se esta assim:
[program:sdz-agent]
directory=/opt/sdz-agent/
command=sh -c "sleep 60 && /opt/sdz-agent/bin/run -S"
user=rubens
environment=
        INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver/ ,
    	LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/
stderr_logfile=/opt/sdz-agent/err.log
stdout_logfile=/opt/sdz-agent/out.log
autorestart=true
startretries=9999

4 git pull

*em caso de conflito

*git checkout nome dos arquivos conflito ou caminho ex: src/*

*git pull

5 rm -r yarn.lock

6 yarn

verificar novamente .env

7 cat .env

.8 /bin/run

tudo ok

9 killall node

10 ps aux | grep node

se ainda estiver rodando algum sdz-agent

*kill -9 processo node
 
11 supervisorctl reload
 
 
 *PROCEDIMENTO MEDIANTE RESULTADO DO PASSO ANTERIOR
