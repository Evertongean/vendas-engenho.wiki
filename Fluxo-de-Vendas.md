# Fluxo de vendas

O fluxo parte da montagem do carrinho, passa pela confirmação do pagamento e termina com a gravação local da venda.

## Visão do processo

```mermaid
flowchart TD
    A[Selecionar produtos] --> B[Ajustar quantidades]
    B --> C[Calcular itens e total]
    C --> D{Total maior que zero?}
    D -- Não --> B
    D -- Sim --> E[Escolher pagamento]
    E --> F{Forma escolhida}
    F -- Dinheiro --> G[Informar valor recebido]
    G --> H{Valor suficiente?}
    H -- Não --> G
    H -- Sim --> J[Criar e salvar registro]
    F -- PIX --> I[Gerar QR Code e confirmar recebimento]
    I --> J
    J --> K[Limpar venda atual]
    K --> L[Atualizar histórico local]
```

## 1. Seleção dos itens

A tela de venda carrega o catálogo e os preços fornecidos pelo `SettingsContext`. Para cada produto, o operador pode:

- adicionar ou remover uma unidade;
- digitar uma quantidade inteira não negativa;
- manter o botão de remoção pressionado para zerar o item;
- usar voz para propor produtos e quantidades e confirmar o resultado em um modal.

Quantidades inválidas são normalizadas. Somente produtos com quantidade positiva compõem os itens da venda.

## 2. Cálculo da venda

Para cada item, o subtotal é `preço unitário × quantidade`, arredondado para duas casas decimais. O contexto soma os subtotais para obter o total e soma as quantidades para exibir o número de itens.

Esses valores são derivados do estado atual; qualquer alteração de quantidade ou preço provoca novo cálculo.

## 3. Abertura do pagamento

O botão **Finalizar venda** exige total maior que zero. A tela de pagamento também verifica se ainda existem itens; se a venda estiver vazia, informa o problema e retorna à rota inicial.

## 4. Pagamento em dinheiro

O valor digitado é convertido e comparado ao total. O troco é calculado por `valor recebido - total`, limitado ao mínimo de zero.

O botão de confirmação permanece desabilitado quando o valor é insuficiente ou enquanto a venda está sendo salva.

## 5. Pagamento por PIX

O aplicativo exige chave PIX, nome do recebedor e cidade. Com os dados completos, gera localmente um payload para o valor exato, exibe o QR Code e oferece o texto Copia e Cola.

O operador confirma manualmente em **Pagamento recebido**. Não há integração bancária que valide a transação.

## 6. Registro e conclusão

Na confirmação, `SaleContext` cria um registro com:

- identificador único local;
- cópia dos itens e valores;
- total e forma de pagamento;
- valor recebido e troco;
- data e hora em formato ISO.

O registro é inserido no início da lista persistida em AsyncStorage. Apenas depois de salvar com sucesso o aplicativo limpa o carrinho, informa a conclusão e retorna à tela de venda. Em caso de falha, o carrinho é preservado para nova tentativa.

## 7. Atualização do histórico

O estado local recebe a nova lista assim que a gravação termina. A aba Histórico considera somente registros dentro da semana operacional atual, ordena do mais recente para o mais antigo e recalcula os resumos conforme o filtro escolhido.
