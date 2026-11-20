# Funcionalidades

Esta página descreve apenas comportamentos presentes no código atual do **Venda do Engenho**.

## Vendas

- Exibição dos produtos definidos no catálogo padrão.
- Inclusão e remoção unitária por botões.
- Edição direta da quantidade com teclado numérico.
- Limpeza da quantidade de um produto ao manter pressionado o botão de remoção.
- Cálculo automático de subtotais, quantidade de itens e valor total.
- Bloqueio da finalização enquanto o carrinho estiver vazio.

O registro salvo preserva os itens, quantidades, preços unitários, subtotais, total, forma de pagamento, valor recebido, troco e data de criação.

## Pagamentos

### Dinheiro

O usuário informa o valor recebido. O aplicativo calcula o troco e somente habilita a confirmação quando o valor cobre o total da venda.

### PIX

Com chave, nome do recebedor e cidade configurados, o aplicativo gera localmente um payload PIX com o valor da venda. Esse conteúdo é apresentado como QR Code e pode ser copiado.

A conclusão ocorre quando o operador toca em **Pagamento recebido**. Não existe confirmação bancária automática.

## Histórico e resumos

O histórico exibe as vendas da semana operacional atual e permite filtrar por dia da semana. Para o conjunto visível, calcula:

- total vendido;
- quantidade de vendas;
- total recebido em dinheiro;
- total recebido por PIX.

Cada registro mostra data, horário, itens, preços, subtotais e forma de pagamento. Vendas em dinheiro também mostram valor recebido e troco.

A semana operacional começa no domingo às 12h e termina no domingo seguinte às 12h, conforme a lógica implementada em `src/utils/week.ts`.

## Configurações

- Edição e validação dos preços de todos os produtos do catálogo.
- Configuração da chave PIX, do nome do recebedor e da cidade.
- Alternância entre temas claro e escuro.

Os produtos em si são definidos no código; a interface altera somente seus preços.

## Persistência de dados

O AsyncStorage usa chaves separadas para vendas, preços, dados PIX e tema. Os dados continuam disponíveis após fechar o aplicativo, mas permanecem vinculados à instalação local.

Falhas ao gravar uma venda impedem sua finalização e exibem uma mensagem para nova tentativa. Dados inválidos lidos do histórico são descartados pela validação básica do contexto.

## Funcionalidades complementares

O recurso de venda por voz reconhece fala em português brasileiro, interpreta produtos e quantidades, apresenta uma revisão e só então adiciona os itens confirmados ao carrinho.

O funcionamento depende de permissão de microfone, serviço de reconhecimento disponível no dispositivo e uma build que contenha o módulo nativo `expo-speech-recognition`. Por esse motivo, não deve ser testado no Expo Go.

## Recursos não implementados

Atualmente não há sincronização, backup, exportação do histórico, relatórios por período arbitrário, autenticação ou confirmação automática de PIX. Veja [Limitações e melhorias](https://github.com/Evertongean/vendas-engenho/wiki/Limitacoes-e-Melhorias).
