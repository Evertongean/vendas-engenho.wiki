# Visão geral

O **Venda do Engenho** é um aplicativo mobile para apoiar o atendimento e o controle de vendas de produtos de um engenho. Ele concentra as etapas essenciais da operação em uma interface direta: informar itens, acompanhar o total, registrar o pagamento e consultar o movimento semanal.

## Problema resolvido

Durante um atendimento, cálculos manuais e registros separados tornam o processo mais lento e sujeito a erros. O aplicativo reduz esse atrito ao manter o catálogo disponível na tela, recalcular a venda a cada alteração e registrar o resultado em um histórico local.

## Contexto de utilização

O fluxo foi projetado para uso no próprio ponto de venda, principalmente em celular e com orientação de tela em modo retrato. O vendedor pode operar a venda por toque e, em dispositivos compatíveis, usar reconhecimento de fala para acrescentar produtos e quantidades.

## Fluxos principais

1. Selecionar produtos e suas quantidades.
2. Conferir a quantidade total de itens e o valor da venda.
3. Escolher dinheiro ou PIX na tela de pagamento.
4. Validar o recebimento e salvar a venda.
5. Consultar os detalhes e os totais da semana no histórico.
6. Ajustar preços, dados PIX e aparência nas configurações.

Consulte [Fluxo de vendas](https://github.com/Evertongean/vendas-engenho/wiki/Fluxo-de-Vendas) para o detalhamento completo.

## Funcionamento local

Não há backend ou sincronização remota implementados. O AsyncStorage mantém no dispositivo:

- histórico de vendas;
- preços personalizados dos produtos;
- chave, nome do recebedor e cidade usados no PIX;
- preferência entre tema claro e escuro.

O QR Code e o texto PIX Copia e Cola também são gerados localmente. A confirmação de que o pagamento PIX foi recebido é manual; o aplicativo não consulta bancos ou serviços financeiros.

## Características gerais

- navegação por abas entre venda, histórico e configurações;
- tela separada para finalização do pagamento;
- cálculos monetários arredondados para duas casas decimais;
- histórico semanal com filtros de domingo a sábado;
- temas claro e escuro;
- reconhecimento de voz como recurso complementar dependente do dispositivo e de uma build nativa.

## Escopo atual

O catálogo é definido no código, embora os preços possam ser editados no aplicativo. Não existem cadastro livre de produtos, contas de usuário, nuvem, backup, exportação ou relatórios por intervalo personalizado.
