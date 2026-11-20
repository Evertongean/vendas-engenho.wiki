# Arquitetura

O **Venda do Engenho** é uma aplicação React Native organizada por funcionalidades simples. Expo Router cuida da navegação, Context API concentra os estados compartilhados e AsyncStorage fornece persistência local.

## Organização de diretórios

```text
Front/venda-engenho/
├── assets/                 # Imagens, ícones e recursos visuais
├── scripts/                # Script utilitário do template Expo
├── src/
│   ├── app/                # Rotas e telas
│   │   ├── (tabs)/         # Venda, histórico e configurações
│   │   ├── _layout.tsx     # Providers, tema e pilha principal
│   │   └── pagamento.tsx   # Finalização da venda
│   ├── components/         # Cartão de produto, modal e elementos visuais
│   ├── constants/          # Paleta dos temas
│   ├── context/            # Estado compartilhado e persistência
│   ├── data/               # Produtos e preços padrão
│   ├── hooks/              # Tema, esquema de cor e voz
│   ├── types/              # Modelos de venda e configurações
│   └── utils/              # Moeda, PIX, voz e datas semanais
├── app.json                # Metadados e plugins Expo
├── eas.json                # Perfis do EAS Build
└── package.json            # Dependências e scripts
```

## Navegação com Expo Router

`src/app/_layout.tsx` monta os providers e uma pilha com duas áreas:

- `(tabs)`: navegação principal por abas;
- `pagamento`: tela empilhada aberta durante a finalização.

`src/app/(tabs)/_layout.tsx` declara as abas **Histórico**, **Venda** e **Configurações**. Os arquivos das telas funcionam como rotas por convenção do Expo Router.

```mermaid
flowchart LR
    V[Venda] --> P[Pagamento]
    P --> V
    V --- H[Histórico]
    V --- C[Configurações]
```

## Estado compartilhado

### SettingsContext

Responsável por carregar, validar e salvar:

- preços dos produtos;
- dados do recebedor PIX;
- tema claro ou escuro.

O catálogo inicial vem de `src/data/products.ts`. Os preços persistidos são aplicados a esse catálogo, portanto não há cadastro dinâmico de produtos.

### SaleContext

Mantém as quantidades da venda atual, deriva itens e totais e expõe operações para alterar o carrinho. Também cria registros imutáveis da venda e carrega ou salva o histórico.

O `SettingsProvider` envolve o `SaleProvider`, pois os itens e cálculos da venda usam os preços fornecidos pelas configurações.

## Componentes, hooks e utilitários

- `ProductCard`: exibe um produto e seus controles de quantidade.
- `VoiceSaleModal`: permite revisar o resultado interpretado da fala.
- `use-theme`: fornece as cores do tema escolhido.
- `use-voice-sale-recognition`: gerencia permissão, eventos e estados do módulo de fala.
- `money.ts`: converte, formata e arredonda valores monetários.
- `week.ts`: define a semana operacional e os filtros do histórico.
- `pix.ts`: gera o payload PIX e seu CRC16.
- `voiceParser.ts`: normaliza a fala e associa termos a produtos e quantidades.

## Modelos de domínio

`src/types/sale.ts` define produto, item vendido, registro de venda, quantidades e formas de pagamento. `src/types/settings.ts` define tema, mapa de preços e dados PIX.

Um registro de venda contém uma cópia dos itens e preços vigentes no momento da confirmação. Mudanças futuras de preço não alteram o histórico já salvo.

## Persistência local

O AsyncStorage é acessado pelos contextos com quatro chaves:

| Chave | Conteúdo |
| --- | --- |
| `@venda-engenho:sales` | Lista de vendas |
| `@venda-engenho:products` | Preços personalizados |
| `@venda-engenho:pix-settings` | Chave, nome e cidade do PIX |
| `@venda-engenho:theme` | Tema selecionado |

```mermaid
flowchart TD
    UI[Telas e componentes] --> SC[SaleContext]
    UI --> ST[SettingsContext]
    SC --> AS[(AsyncStorage)]
    ST --> AS
    ST --> SC
```

Não existe repositório remoto, banco de dados externo ou camada de API. A remoção dos dados do aplicativo pelo sistema operacional pode apagar todo o conteúdo persistido.
