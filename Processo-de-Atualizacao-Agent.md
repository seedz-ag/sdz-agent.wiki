**1.**  sudo su<br/>
**1.1** sudo apt install libodbc1<br/>
**2.**  supervisorctl stop all<br/>
**3.**  nano /etc/supervisor/conf.d/sdz-agent.conf<br/>
verificar se esta assim:<br/>
[program:sdz-agent]<br/>
directory=/opt/sdz-agent/<br/>
command=sh -c "sleep 60 && /opt/sdz-agent/bin/run -S"<br/>
user=root<br/>
environment=<br/>
&nbsp;&nbsp;&nbsp;&nbsp; INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver/ ,<br/>
&nbsp;&nbsp;&nbsp;&nbsp; LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/<br/>
stderr_logfile=/opt/sdz-agent/err.log<br/>
stdout_logfile=/opt/sdz-agent/out.log<br/>
autorestart=true<br/>
startretries=999999<br/>

![image](https://user-images.githubusercontent.com/13556738/177647294-ffe426bd-6014-4626-b2a1-ff52dd500ef0.png)

<br/>

**4.**  git pull<br/>

*em caso de conflito<br/>

*git checkout nome dos arquivos conflito ou caminho ex: src/*<br/>

*git pull<br/>

**5.**  remover o lock e e limpar variaveis de ambiente, conforme método de instalação:
 - Instalação com **yarn (arquivo yarn.lock)**: rm -r yarn.lock<br/>
 - Instalação com **npm (arquivo package-lock.json)**: rm -r package-lock.json<br/>
** <br/>
 limpar vaviaveis de ambiente <br/>
- export INFORMIXDIR=<br/>
- export LD_LIBRARY_PATH=<br/>

**6.**  npm i<br/>

verificar novamente .env<br/>

**7.**  cat .env<br/>

**8.**  /bin/run<br/>

tudo ok<br/>

**9.**  killall node<br/>

**10.**  ps aux | grep node<br/>

se ainda estiver rodando algum sdz-agent<br/>

*kill -9 processo node<br/>
 
**11.**  supervisorctl reload<br/>
 
**12.**  verificar  se existem e remover config.json e pastas dto e sql (dentro de config/) <br/>
sudo rm /opt/sdz-agent/config/config.json <br/>
sudo rm -r /opt/sdz-agent/config/dto  <br/>
sudo rm -r /opt/sdz-agent/config/sql  <br/>
 
**<br/>
export INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver<br/>
export LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/<br/>
*em caso de instalacao oracle<br/>
sudo unzip /opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient-basic-linux.x64-21.3.0.0.0.zip -d /opt/sdz-agent/node_modules/sdz-agent-database-oracle/<br/>

 <br/>
 
 *PROCEDIMENTO MEDIANTE RESULTADO DO PASSO ANTERIOR


PROCEDIMENTO PARA LIMPAR OS LOGS<br/>

echo '' > /opt/sdz-agent/out.log <br/>
echo '' > /opt/sdz-agent/err.log <br/>