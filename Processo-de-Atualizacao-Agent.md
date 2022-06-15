**1.**  sudo su<br/>
**2.**  supervisorctl stop all<br/>
**3.**  nano /etc/supervisort/conf.d/sdz-agent.conf<br/>
verificar se esta assim:<br/>
[program:sdz-agent]<br/>
directory=/opt/sdz-agent/<br/>
command=sh -c "sleep 60 && /opt/sdz-agent/bin/run -S"<br/>
user=rubens<br/>
environment=<br/>
        INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver/ ,
    	LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/
stderr_logfile=/opt/sdz-agent/err.log
stdout_logfile=/opt/sdz-agent/out.log
autorestart=true<br/>
startretries=9999<br/>

**4.**  git pull<br/>

*em caso de conflito<br/>

*git checkout nome dos arquivos conflito ou caminho ex: src/*<br/>

*git pull<br/>

**5.**  rm -r yarn.lock<br/>

**6.**  yarn<br/>

verificar novamente .env<br/>

**7.**  cat .env<br/>

**8.**  /bin/run<br/>

tudo ok<br/>

**9.**  killall node<br/>

**10.**  ps aux | grep node<br/>

se ainda estiver rodando algum sdz-agent<br/>

*kill -9 processo node<br/>
 
**11.**  supervisorctl reload<br/>
 
 
 *PROCEDIMENTO MEDIANTE RESULTADO DO PASSO ANTERIOR
