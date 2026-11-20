# Venda do Engenho

Bem-vindo à documentação técnica do **Venda do Engenho**, aplicativo mobile criado para agilizar o registro e o acompanhamento das vendas de um engenho.

Esta Wiki reúne informações para usuários técnicos e pessoas que desejam compreender, executar ou evoluir o projeto. Para uma apresentação resumida, consulte o README do repositório principal.

## Conteúdo da documentação

- [Visão geral](https://github.com/Evertongean/vendas-engenho/wiki/Visao-Geral): propósito, contexto e principais fluxos.
- [Funcionalidades](https://github.com/Evertongean/vendas-engenho/wiki/Funcionalidades): recursos implementados e seus limites.
- [Instalação e execução](https://github.com/Evertongean/vendas-engenho/wiki/Instalacao-e-Execucao): preparação do ambiente e comandos do projeto.
- [Arquitetura](https://github.com/Evertongean/vendas-engenho/wiki/Arquitetura): organização do código, navegação, estado e persistência.
- [Fluxo de vendas](https://github.com/Evertongean/vendas-engenho/wiki/Fluxo-de-Vendas): caminho da seleção de itens ao histórico.
- [Build Android](https://github.com/Evertongean/vendas-engenho/wiki/Build-Android): Development Build e APK de preview.
- [Limitações e melhorias](https://github.com/Evertongean/vendas-engenho/wiki/Limitacoes-e-Melhorias): restrições atuais e sugestões de evolução.

## Visão rápida

O aplicativo permite montar uma venda, calcular totais, receber em dinheiro ou PIX e consultar os registros da semana atual. Preços, dados PIX, tema e vendas são mantidos localmente com AsyncStorage.

O código do aplicativo está em `Front/venda-engenho` e usa React Native, Expo, TypeScript e Expo Router.

## Fonte de verdade

Esta documentação foi elaborada a partir do código e das configurações existentes. Funcionalidades sugeridas para o futuro aparecem separadas das que já estão implementadas.
