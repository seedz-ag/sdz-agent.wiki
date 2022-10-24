---

## Revertendo versão na Instalação do Agent (LINUX)

 - Consulte a versão que deseja retornar:

   Lista das versões estão em: https://github.com/seedz-ag/sdz-agent/branches/all?query=version

 - Acesse o arquivo ***'install.sh'***
  ```bash
  sudo su
  nano install.sh
  ```
 - Acrescente os seguintes comandos, logo abaixo do comando ***"cd sdz-agent"***
  ```bash
  rm -rf node_modules
  git checkout VERSION(ATENÇÃO)
  ```
    ***VERSION(ATENÇÃO):***
    substitua "VERSION" pela versão que deseja retornar. Ex. "git checkout version/1.7.0"
 
 - Execute os passos 4 a 6 da instalação novamente.

---

## Revertendo versão na Atualização do Agent (LINUX)

 - Consulte a versão que deseja retornar:

   Lista das versões estão em: https://github.com/seedz-ag/sdz-agent/branches/all?query=version

 - Inicie os passos da Atualização do Agent

 - Antes de executar o passo 6 da ***Atualização***, execute os seguintes comandos:
  ```bash
  sudo su
  rm -rf node_modules
  git checkout VERSION(ATENÇÃO)
  ```
    ***VERSION(ATENÇÃO):***
    substitua "VERSION" pela versão que deseja retornar. Ex. "git checkout version/1.7.0"
 
 - Execute os passos 6 a 12 da atualização novamente.

## Revertendo versão (WINDOWS)

 - Consulte a versão que deseja retornar:

   Lista das versões estão em: https://github.com/seedz-ag/sdz-agent/branches/all?query=version

 - abra o cmd (como administrador)
 
 - execute os seguintes comandos:
  ```bash
  cd  C:\Program Files (x86)\Seedz\sdz-agent
  git checkout VERSION(ATENÇÃO)
  rmdir s/ node_modules (responda "s" caso apareça solicitação de confirmação)
  del package-lock.json
  npm i
  ```
    ***VERSION(ATENÇÃO):***
    substitua "VERSION" pela versão que deseja retornar. Ex. "git checkout version/1.7.0"
 