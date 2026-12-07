# `--anti-strike`: evita que uma rig deixada sozinha seja suspensa

[English](../en/anti-strike.md) · **Português (Brasil)** · [Voltar ao Keryx](../../README.pt-BR.md)

Para rigs **solo** que rodam por dias sem ninguém olhando. Vem desligada.

## O problema

O node confere cada minerador de um tier: todos precisam responder a todo pedido de IA desse tier
a tempo. Um pedido sem resposta é um **strike** contra o seu endereço de pagamento:

- O strike 1 queima parte dos seus claims de escrow pendentes, o strike 2 queima todos.
- **O strike 3 suspende a parte do minerador por 24 horas.**
- A contagem só volta a zero quando a rig responde a um pedido que o node audita. Ela não some
  com o tempo.
- Um novo strike pode cair no máximo uma vez por hora.

Assim, uma placa que cai numa sexta à noite pode deixar a rig suspensa no sábado de manhã.

## O que a opção faz

- **Nada enquanto está tudo bem.** Um strike sozinho sai barato, e a próxima resposta auditada o
  limpa. Parar de minerar a cada tropeço custaria mais que os strikes.
- **Depois de um strike, a rig se testa.** Ela manda para si mesma um pedido de teste do tier que
  levou o strike e o responde, que é o que limpa a contagem.
- **Os primeiros 30 minutos depois de um strike são de graça:** a rig fica no tier, porque errar
  ainda não custa nada e uma auditoria respondida é a única coisa que limpa a contagem.
- **Depois disso, um tier que não consegue responder para de minerar.** Quando o strike já é antigo
  o bastante para que um erro conte de novo (e, com dois strikes, possa suspender), o tier para de
  minerar enquanto uma destas coisas for verdade:
  - todas as placas do tier estão descansando depois de uma queda;
  - as verificações das suas respostas de IA não conseguem ser acompanhadas;
  - o node está fora há um minuto;
  - o último pedido de teste falhou.

  Um tier que para de minerar deixa de receber pedidos, então não leva o strike que suspenderia
  você.
- **Volta a minerar sozinho** assim que a causa some: a placa voltou, as verificações são
  acompanhadas, o node responde, um teste passa. Um teste que falha é repetido depois de 1, 2, 4...
  até 30 minutos, para que uma placa que não consegue responder não seja carregada de novo a
  noite toda. Com dois strikes, todo tier é testado a cada dez minutos.
- Um tier parado ainda responde ao que já deve. Só a mineração dele para.

## O que custa

O hashrate de um tier enquanto ele está parado. Uma placa que caiu descansa 24 horas depois da
primeira queda, três dias depois da segunda e sete depois da terceira, então um tier com todas as
placas descansando pode ficar parado por esse tempo. É o ponto: um tier parado custa hashrate, um
minerador suspenso custa a parte inteira por um dia.

## Como usar

Coloque `--anti-strike` depois de `--` na sua linha solo. Ela precisa de `--node` e é recusada com
`--pool` (uma rig de pool não tem grupo de tier próprio) e com `--greedy` (as placas se movem entre
uma pool e o node). Com várias rigs no mesmo endereço de pagamento, use em cada uma.

Veja [mineração solo](solo.md) para o resto da configuração e
[problemas](troubleshooting.md) para as linhas `MISSED`.
