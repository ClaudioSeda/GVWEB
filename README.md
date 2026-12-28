# GVWEB

## OTA automatico via GitHub

A placa busca sozinha o firmware novo na pasta `versions` do repositorio
publico https://github.com/ClaudioSeda/GVWEB

### A regra principal: a versao esta DENTRO do binario
- A versao vem de `FW_VERSION`, em `include/config.h`.
- O numero do nome (`ota<N>.bin`) tem que ser igual ao `FW_VERSION` com que
  o arquivo foi compilado. Renomear um `.bin` nao muda a versao.
- `ota0.bin`, se existir, e apenas referencia e nunca e baixado.

### Primeira gravacao (uma vez por placa)
Gravar por cabo (J105). A tabela de particoes e a `min_spiffs.csv`
(2 slots OTA de 1,875 MB), e ela so muda por cabo.

### Publicar uma atualizacao
1. Em `include/config.h`, usar um `FW_VERSION` maior que o ultimo publicado
   (ex.: 2 -> 3) e salvar.
2. Compilar (Build). O terminal deve mostrar
   `OTA: gerado ...\versions\ota3.bin`.
   Se mostrar `FW_VERSION = 0 (gravacao por cabo)`, o `config.h` esta com 0.
3. No GitHub, ENTRAR na pasta `versions` e usar Add file -> Upload files.
4. Enviar somente o `versions\ota3.bin` gerado pelo build. Nao usar o
   `firmware.factory.bin` e nao copiar o `firmware.bin` a mao.
5. Nao fazer Upload por cabo na placa de teste: ela ja ficaria na versao
   nova e o OTA nao teria o que atualizar.

### O que a placa faz
1. Verifica 30 s apos o boot e depois a cada 1 hora.
2. Escolhe o maior `ota<N>.bin` com N maior que a versao instalada.
3. Baixa por HTTPS para o slot livre e confere tamanho e SHA-1.
4. Espera 1 minuto continuo com os 12 canais mutados e reinicia.
5. Confirma o firmware novo cerca de 30 s apos o boot, com WiFi conectado.
   Reset ou queda de energia antes disso volta para o firmware anterior.

Cada versao tem no maximo 3 tentativas. Se o binario for identificado com
versao menor que a do nome, a versao e bloqueada na hora. O bloqueio fica
gravado na placa: corrigir o arquivo com o mesmo numero nao adianta,
publique um numero MAIOR.

### Monitor serial (115200): atualizacao com sucesso
```
[OTA] Nova versao 2 (1375408 bytes), heap livre 131164
[OTA] Atualizacao gravada; aguardando todos os canais mutados
[OTA] Reiniciando no firmware novo
[OTA] Firmware versao 2, particao app1
[OTA] Atualizacao para a versao 2 concluida
```
A ultima linha aparece so no primeiro boot apos a atualizacao. A particao
alterna entre `app0` e `app1` a cada OTA.

### Problemas
| Mensagem / sintoma | Causa | O que fazer |
|---|---|---|
| `ERRO: otaN.bin tem FW_VERSION M` | Binario compilado com o `FW_VERSION` errado | Publicar com numero maior |
| `Versao N bloqueada apos 3 tentativas` | 3 falhas, ou binario com versao errada | Publicar com numero maior |
| `Versao N nao ficou ativa` | Rollback, queda, ou gravacao por cabo depois de um OTA | Conferir o log e o arquivo publicado |
| Nao acha a versao nova | Arquivo fora de `versions/`, nome diferente de `ota<N>.bin`, ou envio recente | Conferir a pasta, aguardar alguns minutos e reiniciar |
| `Falha ao listar versoes (HTTP 403)` | Limite do GitHub: 60 consultas/hora por IP publico | Aguardar 1 hora |
| Nao reinicia depois de gravar | Algum canal aberto | Mutar os 12 canais por 1 minuto |

### Cuidados
- O mesmo arquivo atualiza TODAS as placas, inclusive o `SERVER_HOST`
  compilado nele.
- O binario fica publico: nao colocar senhas ou tokens no firmware.
- Quem escreve no repositorio atualiza as placas: usar autenticacao em dois
  fatores no GitHub.
- Manter o pioarduino fixo em `55.03.311` (core 3.3.11) no `platformio.ini`;
  testar antes de publicar se mudar o core.
