# Windows

[English](../en/windows.md) · **Português (Brasil)** · [Voltar ao README](../../README.pt-BR.md)

Como instalar o FCKHash no Windows, para qualquer moeda. Guia visual do painel web integrado
(`http://127.0.0.1:4455` ou `http://IP-DA-RIG:4455`): [Painel Web e Hub Multi-Rig](panel.md). Os
valores da sua moeda estão na página dela: [Keryx](../../coins/keryx/README.pt-BR.md#start-keryxsh-linux-e-start-keryxbat-windows), [Vela](../../coins/vela/README.pt-BR.md#start-velash-linux-e-start-velabat-windows), [Proxima](../../coins/proxima/README.pt-BR.md#start-proximash-linux-e-start-proximabat-windows), [NEB](../../coins/neb/README.pt-BR.md#start-nebsh-linux-e-start-nebbat-windows), [Numen](../../coins/numen/README.pt-BR.md#start-numensh-linux-e-start-numenbat-windows).

## Antes de começar

- Windows 10 ou 11, 64 bits.
- Driver NVIDIA 580 ou mais novo, do site da NVIDIA ou do NVIDIA app. O pacote traz as
  bibliotecas CUDA.
- Uma placa que a sua moeda suporte, e o espaço em disco que a página da moeda pede, ao lado do
  miner.

## Instalar

1. Baixe o `fckhash-windows-1.6.5.zip` na
   [página da release](https://github.com/fearke85/fckhash-miner/releases/tag/v1.6.5).
2. Extraia numa pasta só dele, por exemplo `C:\fckhash`.
3. Clique com o botão direito no `start-keryx.bat` (Vela: `start-vela.bat`) e escolha **Editar** (ou abra no Bloco de Notas).

## Configurações no script de start

Cada moeda tem o seu script: `start-keryx.bat` para o Keryx, `start-vela.bat` para o Vela, `start-numen.bat` para o Numen.
Deixe uma linha sem comentário, a da pool ou a do solo, e coloque o seu endereço em `-wallet`. A pool, o node e os
outros valores estão na página da moeda.

As outras opções vão nessa mesma linha. Opções do miner: [options.md](options.md).

## Rodar

Salve o script e dê dois cliques nele. Deixe a janela aberta: fechar a janela para o miner.
Quando o CUDA morre numa placa, o miner sai e o script inicia ele de novo depois de 3 segundos.

### O painel no menu Iniciar

A primeira execução adiciona o **FCKHash Panel** ao menu Iniciar, com o ícone do FCKHash. Ele abre
o painel no navegador padrão; o miner não precisa estar rodando, e o navegador então avisa que o
endereço não respondeu.

Para o item voltar depois de mover a pasta ou mudar a `-panel`, rode num Prompt de Comando:

```
fckhash.exe -shortcut
```

Para tirar, apague o **FCKHash Panel** do menu Iniciar.

Para uma janela sem a barra do navegador, instale o painel como app: abra no Edge ou no Chrome e
aperte **Instalar**. É esse item que você fixa na barra de tarefas.

## Mineração dupla

Uma placa pode minerar Proxima junto com Keryx no Windows: o miner mede cada placa na primeira
partida e só a divide quando as duas moedas fazem mais trabalho juntas do que uma sozinha. Some as
flags `-dual*` ao `start-keryx.bat`; a [página do Keryx](../coins/keryx/README.pt-BR.md#proxima-nas-mesmas-placas)
tem os valores da pool. Uma placa que divide fica com os clocks e a ventoinha que você der em
`-lock-cclock`, `-cclock` e `-fan`; o auto OC a deixa em paz. `-dual-keep 100` deixa a placa só com
o Keryx.

A Pearl junto com o Keryx pelo Fl4shMiner (`-dual-miner`) roda só no Linux e no HiveOS: o Windows
não deixa dois programas rodarem na mesma placa ao mesmo tempo. Numa placa só dela, a Pearl roda no
Windows: [uma moeda diferente em cada placa](options.md#uma-moeda-diferente-em-cada-placa).

## WSL

O miner Linux roda no WSL 2, mas o CUDA do WSL não é suportado para mineração: na nossa rig (WSL
3.0.5.0, driver NVIDIA 617.42 e 621.24) ele falha ao iniciar o CUDA, então o miner avisa e minera
uma moeda. Atualize o WSL (`wsl --update`) e reinstale o driver Windows mais recente da NVIDIA com
o componente **WSL**, depois reinicie; o caminho pelo App/Windows Update pode deixar as
bibliotecas do WSL numa versão antiga. Os clocks, ventoinhas e overclock são no Windows, não dentro
do WSL. Para duas moedas use o miner nativo do Windows acima.

## Atualizar para uma versão nova

Instale versões novas direto pelo [Painel Web](panel.md) (aperte **Instalar** no topo, ative o
**Auto-update**, ou use **Instalar em todas as rigs** a partir do Hub): o seu arquivo de start, os
ajustes, o histórico e a pasta `data` ficam intactos, e o miner volta sozinho para a versão anterior
se a nova não minerar.

Se você apertar **Instalar** e voltar a mesma versão, feche o FCKHash, abra de novo e aperte
**Instalar** mais uma vez. Isso acontece quando o miner não foi fechado desde a atualização anterior.

Para atualizar à mão, extraia o zip novo por cima da pasta antiga e escolha **Ignorar** (**Skip**)
ao perguntar se deseja substituir o seu `start-*.bat`. O que o miner guarda fica em `data` e é
mantido.

Vindo da fear-miner: renomeie a pasta `fear-miner` para `fckhash` e extraia por cima dela. A
primeira execução move sozinha o que o miner guarda (`keryx`, `vela`, o log) para `data`; os
modelos não são baixados de novo. O que ele não usa mais vai para `data\old`: apague essa pasta
quando o miner estiver minerando como antes.

## Onde fica cada coisa

| O quê | Onde |
| --- | --- |
| Log com avisos, erros e relatórios de crash | `data\logs\log.txt` ao lado do `fckhash.exe` |
| Dados que o miner guarda | `data`, uma pasta por moeda. Faça backup de `data\keryx\escrow`. Defina `FCKHASH_DATA_DIR` para mudar o local |
| Hashrate e shares | `http://127.0.0.1:4060/stats` no navegador |
