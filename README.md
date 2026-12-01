# Entrega sem reentrega: aba de comunicação com o entregador

Protótipo interativo de uma ideia para reduzir reentregas em marketplaces, nascida de um problema real que vivi como cliente.

> **Projeto conceitual, sem vínculo com a Shopee.** Dados, rota e tempos são fictícios.

**Demonstração online:(https://mariadiellen.github.io/entrega-sem-reentrega/)

## O problema

Comprei um item grande e pesado pela Shopee. O entregador foi até o meu endereço, não consegui receber na hora e o pedido voltou ao centro logístico. O único aviso veio quase 6 horas depois de o pedido sair para entrega, em uma mensagem genérica sobre um "imprevisto".

Se ele tivesse conseguido me avisar que estava lá, eu teria pedido alguns minutos ou autorizado um vizinho a receber, e a reentrega teria sido evitada.

Cada tentativa falha pesa para todos: o cliente espera mais, a empresa paga uma nova tentativa e o entregador perde tempo na rota.

## A ideia

Uma nova aba de **Comunicação** no rastreio do pedido:

- **Chat temporário:** liberado só enquanto o pedido está com o entregador, com duas respostas rápidas: combinar uma espera ou deixar com o vizinho.
- **GPS para itens grandes:** mapa com a posição do entregador e os minutos que faltam para chegar.
- **Cronômetro de 3 minutos:** quando o entregador envia a mensagem de chegada, o cliente tem 3 minutos para responder. Passado o tempo, o entregador segue a rota e não fica preso esperando.
- **Palavra-chave como autorização:** a verificação que já existe no pedido serve para autorizar a entrega a um vizinho, com foto como comprovante.
- **Privacidade:** o telefone de ninguém é exibido, e o chat fecha depois da entrega.

## Como usar o protótipo

Toque em **Ver demonstração completa** para rodar tudo automaticamente, ou use os botões para simular passo a passo:

1. **Pedido saiu para entrega:** o mapa mostra o entregador se aproximando.
2. **Entregador chegou e ninguém atende:** o entregador envia a mensagem e o cronômetro de 3 minutos começa.
3. **Responda na aba Comunicação** (esperar ou vizinho), ou use **Deixar os 3 minutos acabarem** para ver o que acontece sem resposta.

## Decisões de design

- **Respostas rápidas em vez de texto livre:** o entregador está em movimento e precisa de respostas claras e curtas.
- **Chat temporário:** abre com a saída para entrega e fecha após a entrega.
- **Prazo para responder:** protege o tempo da rota do entregador.
- **GPS só para itens grandes:** onde a presença de alguém para receber faz mais diferença.

## Como visualizar

O protótipo é um único arquivo HTML, sem dependências.

- **Localmente:** baixe `prototipo-aba-comunicacao.html` e abra no navegador.
- **GitHub Pages:** renomeie o arquivo para `index.html`, vá em **Settings > Pages** e publique a branch `main` na raiz.

## Tecnologias

HTML, CSS e JavaScript puro. O mapa é um SVG animado e os dados são simulados.

## Sobre este projeto

Alguns marketplaces já abordam essa solução de formas diferentes, então não tenho a pretensão de apresentar uma novidade. Também não conheço os detalhes internos de cada empresa, como custos, regras de segurança e limites da operação. Por isso, trato isto como uma ideia e uma hipótese a validar, nascida de uma experiência real, para ajudar a melhorar o processo de entrega.

## Próximos passos

- Validar com clientes e entregadores se o problema é frequente.
- Medir o impacto nas reentregas.
- Testar a solução em um piloto pequeno.

## Aviso

Marca, mascote e telas da Shopee pertencem à Shopee e aparecem apenas como referência. A tela do pedido foi editada para ocultar dados pessoais.

## Autora

**Maria Diellen**
[LinkedIn](https://www.linkedin.com/in/maria-diellen) | [GitHub](https://github.com/MariaDiellen)
