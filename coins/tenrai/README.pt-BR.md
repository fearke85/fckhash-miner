# Tenrai

[English](README.md) · **Português (Brasil)** · [Todas as moedas](../../README.pt-BR.md)

Minerando Tenrai (TRAI) com o FCKHash. Algoritmo: `tenrai` (TenQ). Mineração em pool na
**Suprnova**, ou solo no seu próprio nó Tenrai.

O minerador mostra a velocidade em **MH/s**.

## Placas

- NVIDIA Turing ou mais nova (RTX 20xx, 30xx, 40xx, 50xx) com **4 GB de memória ou mais**: o
  trabalho mantém uma tabela de 2 GiB na memória da placa e precisa de uns 2,6 GiB livres.
- NVIDIA H100, H200 e B200, a partir da 1.5.1. Medido em bancada: cerca de 13,4 MH/s numa H100 NVL
  no limite de 400 W dela. H200 e B200 ainda não foram testadas.
- Pascal (GTX 10xx) e anteriores não são suportadas.
- Uma tabela nova é construída no início e de novo a cada cerca de 29 horas; cada placa leva
  alguns segundos e a mineração segue logo depois.
- Mantenha o driver NVIDIA atualizado. Num driver que não aceita o código mais novo do
  minerador a placa ainda minera, mais devagar, e o log avisa.
- **Overclock:** `-auto-oc` e `-offset-tuning` ajustam as placas que minerem Tenrai: o lock do
  núcleo, o undervolt e o clock da memória, para o melhor MH/s por watt. Aqui o clock da memória
  define a velocidade, então ele é um dos que se mexem. Partem dos perfis das RTX 20, 30, 40 e 50;
  o primeiro ajuste de cada placa leva um tempo.

## Configuração

Instale o pacote com o guia da sua plataforma e configure pelo [Painel Web](../../docs/pt-BR/panel.md)
(`http://IP-DO-RIG:4455`) ou use os valores abaixo.

### Pool

| Pool | `-pool` no Linux e Windows | URL do pool na HiveOS | Login (`-wallet` / `-user`) | Senha (`-password`) |
| --- | --- | --- | --- | --- |
| **Suprnova (GPU)** | `stratum+tcp://trai.suprnova.cc:8684` | `stratum+tcp://trai.suprnova.cc:8684` | Seu endereço TRAI (`.WORKER`) | `x` |
| **Suprnova (SSL)** | `stratum+ssl://trai.suprnova.cc:8686` | `stratum+ssl://trai.suprnova.cc:8686` | Seu endereço TRAI (`.WORKER`) | `x` |

### Flight sheet da HiveOS

| Campo | Valor |
| --- | --- |
| Miner name | `fckhash` |
| Installation URL | `https://github.com/fearke85/fckhash-miner/releases/download/v1.5.1/fckhash-1.5.1.tar.gz` |
| Hash algorithm | `tenrai` (ou ponha `-coin tenrai` em Extra config arguments) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+tcp://trai.suprnova.cc:8684` |
| Password | `x` |
| Extra config arguments | `-coin tenrai` |

Guia de instalação: [HiveOS](../../docs/pt-BR/hiveos.md).

### start-tenrai.sh (Linux) e start-tenrai.bat (Windows)

A linha da Suprnova já vem pronta. Ponha seu endereço TRAI em `-wallet`:

| O quê | Valor |
| --- | --- |
| `-wallet` | Seu endereço TRAI |
| `-worker` | Um nome para este rig no pool |
| `-pool` | `stratum+tcp://trai.suprnova.cc:8684` |

Guias de instalação: [Linux](../../docs/pt-BR/linux.md) · [Windows](../../docs/pt-BR/windows.md).

### Solo com o seu próprio nó Tenrai

Rode o nó com o endpoint de mineração ligado (`127.0.0.1:28702` na rede principal) e aponte o
FCKHash para ele. Os blocos pagam o endereço de `-wallet`:

```
./fckhash -coin tenrai -node 127.0.0.1:28702 -wallet SEU_ENDERECO_TRAI
```

## Opções do Tenrai

As opções da moeda levam dois hifens:

| Opção | O que faz |
| --- | --- |
| `--tag TEXTO` | Um nome que o explorer mostra ao lado dos blocos que este minerador encontra: até 20 letras, dígitos, espaços e `. _ - / : + @ # ( ) !` |

## Taxa do desenvolvedor

1% do tempo de mineração vai para o endereço do desenvolvedor, na Suprnova, qualquer que seja a
forma como você minera.

## Ajuda

- [Discord](https://discord.gg/uK93NPAhbd)
- [Abra uma issue](https://github.com/fearke85/fckhash-miner/issues/new/choose) e anexe a exportação de log do painel ou o `log.txt`
