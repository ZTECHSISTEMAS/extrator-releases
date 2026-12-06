# extrator-releases

Pacotes de atualização (somente `.zip`) do Extrator. O código-fonte fica no repositório privado `extrator`.

## O que tem aqui

Só as **Releases**: cada versão traz

| Arquivo | Para quê |
|---|---|
| `extrator-X.Y.Z.zip` | Pacote de atualização do servidor (portal, APIs e agente), compilado |
| `extrator-X.Y.Z.zip.sha256` | Conferência de integridade do pacote |
| `versao.json` | Número, data e notas da versão; é o que o portal lê para saber se há versão nova |
| `extrator-instalador-X.Y.Z.zip` | Instalador do atualizador, para rodar uma vez no servidor |

Nenhum pacote leva arquivo de configuração, senha ou dado de cliente.

## Como é usado

O servidor do Extrator baixa daqui, sem token:

- versão mais recente: `releases/latest/download/versao.json`
- pacote de uma versão: `releases/download/vX.Y.Z/extrator-X.Y.Z.zip`

As versões são publicadas pelo `publicar.sh` do repositório privado, depois de passarem em um teste de instalação e atualização de ponta a ponta. Não publicar nada aqui à mão.
