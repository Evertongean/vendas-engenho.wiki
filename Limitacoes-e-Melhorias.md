# Limitações e melhorias

Esta página separa restrições observadas no código atual de possibilidades de evolução. As sugestões não representam funcionalidades já disponíveis.

## Limitações atuais confirmadas

### Dados restritos ao dispositivo

Vendas e configurações ficam apenas no AsyncStorage. Não há conta, sincronização ou cópia remota. Desinstalação, limpeza de dados ou perda do aparelho podem eliminar o histórico.

### Histórico sem exportação

O aplicativo mostra a semana operacional atual, com filtro por dia, mas não exporta os registros e não oferece busca ou seleção de períodos anteriores.

### Catálogo fixo

Produtos são declarados em `src/data/products.ts`. A tela de configurações permite alterar preços, mas não cadastrar, renomear, desativar ou remover produtos.

### PIX com confirmação manual

O QR Code e o Copia e Cola são gerados localmente. O aplicativo não consulta uma instituição financeira e depende do operador para confirmar o recebimento.

### Reconhecimento de voz dependente do ambiente

Venda por voz requer build nativa, permissão de microfone e serviço de fala compatível. O reconhecimento pode falhar por indisponibilidade, idioma, rede, ruído ou interpretação do comando.

### Ausência de testes automatizados no projeto

O `package.json` não contém script nem dependências específicas para testes unitários ou de interface. A validação atual disponível por script é o lint.

## Melhorias futuras sugeridas

### Exportação do histórico

Permitir exportar vendas em CSV ou PDF facilitaria prestação de contas e análise externa. A exportação deve respeitar filtros e preservar os valores registrados no momento da venda.

### Backup e restauração

Um mecanismo explícito de backup local ou sincronização autenticada reduziria o risco de perda. A evolução deve considerar migração de esquema, privacidade e resolução de conflitos.

### Relatórios por período

Filtros por intervalo de datas, produto e forma de pagamento podem complementar o resumo semanal com indicadores mensais e comparações.

### Gestão do catálogo

Cadastro, edição, ordenação e desativação de produtos pela interface eliminariam a necessidade de alterar o código para ajustar o catálogo.

### Aprimoramentos de usabilidade

- ação segura para consultar e gerenciar dados mais antigos;
- mensagens mais detalhadas em falhas de persistência;
- confirmação adicional antes de abandonar uma venda em andamento;
- acessibilidade e testes em diferentes tamanhos de tela.

### Qualidade e manutenção

Testes para cálculos monetários, payload PIX, semana operacional, parser de voz e contextos diminuiriam o risco de regressões. Testes de fluxo poderiam cobrir pagamento, falha de gravação e carregamento do histórico.

## Critério para novas funcionalidades

Uma melhoria só deve migrar desta página para [Funcionalidades](https://github.com/Evertongean/vendas-engenho/wiki/Funcionalidades) depois de implementada e validada no código.
