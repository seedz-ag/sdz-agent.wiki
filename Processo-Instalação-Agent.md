# Instalação Linux

**1.** sudo su <br/>
**2.** nano install.sh<br/>
**3.** **Copiar o conteúdo abaixo e colar dentro do install.sh e salvar o arquivo**; <br/> 
SUPERVISOR_FILE=/etc/supervisor/conf.d/sdz-agent.conf<br/>
USER=$(/usr/bin/whoami)<br/>
cd /opt<br/>
sudo sed -i 's/br\.//g' /etc/apt/sources.list <br/>
sudo apt-get update <br/>
sudo apt install -y curl g++ cmake git supervisor unzip libodbc1<br/>
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash <br/>
export NVM_DIR="$HOME/.nvm"<br/>
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" <br/>
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"<br/>
nvm install 12.22.10<br/>
sudo ln -s $NVM_DIR/versions/node/v12.22.10/bin/npm /usr/bin/npm<br/>
sudo ln -s $NVM_DIR/versions/node/v12.22.10/bin/node /usr/bin/node<br/>
npm config set user 0<br/>
npm config set unsafe-perm true<br/>
sudo mkdir sdz-agent<br/>
sudo chmod 777 sdz-agent<br/>
git clone https://github.com/seedz-ag/sdz-agent.git sdz-agent<br/>
sudo chmod 777 sdz-agent/output<br/>
cd sdz-agent<br/>
sudo cp .env.example .env<br/>
rm package-lock.json<br/>
npm i<br/>
sudo chmod a+x ./bin/run<br/>
sudo cp -R ./node_modules/informixdb/installer/onedb-odbc-driver/lib/cli/libthcli.so /lib<br/>
sudo cp -R ./node_modules/informixdb/installer/onedb-odbc-driver/lib/esql/libifgl* /lib<br/>
export INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver<br/>
export LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/<br/>
sudo unzip /opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient-basic-linux.x64-21.3.0.0.0.zip -d /opt/sdz-agent/node_modules/sdz-agent-database-oracle/<br/>
sudo touch $SUPERVISOR_FILE<br/>
sudo chmod 777 $SUPERVISOR_FILE<br/>
sudo echo "[program:sdz-agent]<br/>
directory=/opt/sdz-agent/<br/>
command=sh -c 'sleep 60 && /opt/sdz-agent/bin/run -S'<br/>
autorestart=true<br/>
startretries=999999<br/>
user=$USER<br/>
environment=<br/>
        INFORMIXDIR=/opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver/ ,<br/>
    	LD_LIBRARY_PATH=/opt/sdz-agent/node_modules/sdz-agent-database-oracle/instantclient_21_3/<br/>
stderr_logfile=/opt/sdz-agent/err.log<br/>
stdout_logfile=/opt/sdz-agent/out.log" >> $SUPERVISOR_FILE<br/>

**4**. Dar permissão de leitura e escrita no arquivo install.sh
   `chmod u+x ./install.sh`<br/>
**5.** executar
   `./install.sh`<br/>
**6.** executar
   `source ~/.bashrc`


## **Configuração**
**1.** Configurar o env <br/>
    `nano /opt/sdz-agent/.env`
e configurar os dados abaixo;<br/>
_CLIENT_ID=<br/>
CLIENT_SECRET=<br/>
ISSUER_URL=<br/>
WS_SERVER_URL=<br/>
API_URL=_<br/>
Link Producao <br/>
_API_URL=https://api-prod.seedz.ag/integration/v1<br/>
ISSUER_URL=https://api-prod.seedz.ag/auth/oidc<br/>
WS_SERVER_URL=wss://api-prod.seedz.ag_<br/>
link Sandbox <br/>
_API_URL=https://api-sandbox.seedz.ag/integration/v1<br/>
ISSUER=https://api-sandbox.seedz.ag/auth/oidc<br/>
WS_SERVER_URL=wss://api-sandbox.seedz.ag_<br/>

## **INFORMIX**
**1.** Preencher sqlhosts (preeencher ou substituir as variaveis server host e port)<br/>
sudo nano /opt/sdz-agent/node_modules/informixdb/installer/onedb-odbc-driver/etc/sqlhosts<br/>
${server} onsoctcp ${host} ${port}<br/>
exemplo de como deve ficar o arquivo: ol_standard onsoctcp 192.168.0.1 5098


## **Ativação do serviço**
**1.** Excecutar(validar se esta com credenciais e configs corretas) <br/>
 ./bin/run --sqlDays=1 <br/>
**2.** Excecutar <br/>
 _supervisorctl reload_ <br/>
**3.** Validar se o serviço esta rodando<br/>
   _cat /opt/sdz-agent/out.log_<br/>
_cat /opt/sdz-agent/err.log_<br/>


# Instalação Docker

**1.** sudo su<br/>
**2.** Na pasta onde será executada a instancia<br/>
criar um arquivo `nano docker-compose.yml`<br/>
**3.** Criar pasta configs<br/>
`mkdir config`<br/>
Criar pasta config/DTO<br/>
`mkdir config/dto`<br/>
Criar pasta pasta config/SQL<br/>
`mkdir config/sql`<br/>

**4.** Dar permissão nas pastas
`chmod 777 -R config`<br/>

**5.** Copiar o conteúdo do link abaixo e colar dentro do docker-compose.yml e salvar o arquivo; <br/>
**_Manter a indentação original do arquivo_**  <br/>
https://github.com/seedz-ag/sdz-agent/blob/master/docker-compose.yml<br/>

Dentro do mesmo arquivo configurar;<br/>
_CLIENT_ID=<br/>
CLIENT_SECRET=<br/>
ISSUER_URL=<br/>
WS_SERVER_URL=<br/>
API_URL=_<br/>

**6.** Carregar imagem Docker
`docker-compose up -d ./`<br/>
Este comando irá baixar a imagem docker mais atual, instalar e configurar o serviço.  <br/>

**7.** Validar instalação
 _Validação ambiente Seedz_<br/>
Verificar se o cliente_Id esta aparecendo na lista de conexões. <br/>
Executar comando `ls` no index. <br/>
 
_Validação ambiente cliente_<br/>
`docker ps` pegar o numero do container e depois executar abaixo;<br/>
`docker exec -it "numero_container" cat out.log`<br/>
`docker exec -it "numero_container" cat err.log`<br/>


# Instalação Windows

**1.** Baixar o pacote no link: <br/>
https://github.com/seedz-ag/sdz-agent/releases/download/Windows/sdz-agent-setup-1.1.exe<br/>
*Guarde o caminho do path da instalacao.
<br/>

**2.** Instalar o pacote : <br/>
`executar o arquivo baixado como adiministrador`<br/>

**3.** Executar o cmd(prompt de comando) como administrador e seguir executando os próximos passos por ele<br/>
**4.** Executar `pre.cmd` que está no C:\Program Files (x86)\Seedz<br/>
O path pode variar de acordo com a versao do windows, verifique no primeiro passo onde a pasta Seedz foi criada.
<br/>

**5.** Reiniciar o Windows para carregar os pacotes instalados<br/>
**6.** Executar o `clone.cmd` que está no C:\Program Files (x86)\Seedz<br/>
![image](https://user-images.githubusercontent.com/13556738/184221420-44f1565f-682a-4765-96c6-28bd02b8dc8f.png)<br/>

**7.** Configurar o .env.exemple, abrindo ele com o Notepad e salvando com o nome .env (extensão ENV);<br/>
_CLIENT_ID=<br/>
CLIENT_SECRET=<br/>
ISSUER_URL=<br/>
API_URL=<br/>
WS_SERVER_URL=_<br/>
**8.** Verificar se foi criado a pasta logs no seguinte caminho C:\Program Files (x86)\Seedz\sdz-agent\windows\logs, caso não for criado na instalação, criar a pasta manualmente<br/>

**9.** Iniciar o serviço;<br/>
 _Abrir o Executar e digitar `services.msc` alterar na aba Recuperação para "Reiniciar o serviço" nos 3 campos e iniciar o serviço `SDZ-AGENT`<br/>

**10.** Validar instalação<br/>
Validar instalação executando o `bin\run.cmd` no Prompt de Comando<br/> 

 _Validação ambiente Seedz_<br/>
Verificar se o cliente_Id esta aparecendo na lista de conexões. <br/>
Executar comando `dir` no index. <br/>
 
_Validação ambiente cliente_<br/>
Verificar o log na pasta onde o arquivo `.exe` foi instalado e executar `type windows\logs\SDZ-AGENT.log`

