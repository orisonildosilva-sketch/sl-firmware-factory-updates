# SL Firmware Factory — Atualizações

Este repositório público distribui **somente metadados e pacotes compilados de atualização** do SL Firmware Factory.

O código-fonte permanece no repositório privado:
`orisonildosilva-sketch/sl-firmware-factory`.

## Canal DEV

O aplicativo consulta `latest.json` para verificar se existe uma versão mais recente.

Quando um pacote for publicado, o manifesto deverá conter:
- versão semântica;
- canal (`dev` ou `stable`);
- URL HTTPS do pacote ZIP;
- SHA-256 do pacote;
- notas da versão.

## Segurança e preservação de dados

O atualizador deverá aceitar somente URLs HTTPS previamente autorizadas, validar o SHA-256 antes de aplicar o pacote e manter o banco de dados e os firmwares locais fora da pasta substituída pelo aplicativo.

Não publique aqui código-fonte, credenciais, tokens, dados de clientes ou arquivos de configuração privados.

## Estado inicial

O repositório foi criado. Nenhum pacote compilado foi publicado ainda.
