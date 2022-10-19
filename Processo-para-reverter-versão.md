---

## Revertendo versão na Instalação do Agent

 - Consulte a versão que deseja retornar:

   Lista das versões estao em: https://github.com/seedz-ag/sdz-agent/branches/all?query=version

 - Acesse o arquivo ***'install.sh'***
  ```bash
  sudo su
  nano install.sh
  ```
 - Acrescente os seguintes comandos, logo abaixo do comando ***"cd sdz-agent"***
  ```bash
  sudo su
  rm -rf node_modules
  git checkout VERSION(ATENÇÃO)
  nano install.sh
  ```
    ***VERSION(ATENÇÃO):***
    substitua "VERSION" pela versão que deseja retornar. Ex. "git checkout version/1.7.0"
 
 - Execute os passos 4 a 6 da instalação novamente.

---

## Revertendo versão na Atualização do Agent

 - Consulte a versão que deseja retornar:

   Lista das versões estao em: https://github.com/seedz-ag/sdz-agent/branches/all?query=version

 - Inicie os passos da Atualização do Agent

 - Antes de executar o passo 6 da ***Atualização***, execute os seguintes comandos:
  ```bash
  rm -rf node_modules
  git checkout VERSION(ATENÇÃO)
  nano install.sh
  ```
    ***VERSION(ATENÇÃO):***
    substitua "VERSION" pela versão que deseja retornar. Ex. "git checkout version/1.7.0"
 
 - Execute os passos 6 a 12 da atualização novamente.