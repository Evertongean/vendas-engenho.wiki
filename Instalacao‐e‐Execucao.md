# Instalação e execução

Este guia prepara o ambiente de desenvolvimento do **Venda do Engenho** e usa os scripts definidos no `package.json`.

## Pré-requisitos

- Git.
- Node.js e npm em versões compatíveis com o Expo SDK 57.
- Para Android local: Android Studio, Android SDK, emulador ou dispositivo com depuração USB e o ambiente Java exigido pelo Expo/React Native.
- Para iOS local: macOS e Xcode.
- Para builds em nuvem: conta Expo e acesso ao projeto configurado no EAS.

## Clonar e instalar

```bash
git clone https://github.com/Evertongean/vendas-engenho.git
cd vendas-engenho/Front/venda-engenho
npm install
```

O aplicativo não está na raiz do repositório. Execute os comandos npm em `Front/venda-engenho`.

## Iniciar o Expo

```bash
npm start
```

Esse script executa `expo start` e inicia o Metro. Também estão disponíveis:

```bash
npm run web
npm run ios
npm run lint
```

O script de iOS requer macOS/Xcode. A versão web é útil para partes compatíveis da interface, mas não substitui a validação dos recursos nativos.

## Executar no Android

Para gerar e instalar uma build nativa local:

```bash
npm run android
```

O script executa `expo run:android`. O Android SDK deve estar configurado e um emulador ou aparelho deve estar disponível.

Depois que a Development Build estiver instalada, inicie o Metro especificamente para ela:

```bash
npx expo start --dev-client
```

## Módulos nativos

O reconhecimento de fala usa `expo-speech-recognition`, configurado como plugin no `app.json`, e requer permissão de microfone. Ele não está disponível no Expo Go porque depende de código nativo incluído durante a geração do aplicativo.

Use uma Development Build criada por `npm run android`, o perfil `development` do EAS ou outro binário gerado com a configuração atual. Consulte [Build Android](https://github.com/Evertongean/vendas-engenho/wiki/Build-Android).

## Problemas comuns

### O reconhecimento de voz não funciona

Confirme que:

- o aplicativo é uma build nativa, e não o Expo Go;
- a permissão de microfone foi concedida;
- o dispositivo possui um serviço de reconhecimento de fala compatível;
- o Metro foi iniciado com `npx expo start --dev-client` durante o desenvolvimento.

### O PIX não gera QR Code

Preencha chave, nome do recebedor e cidade na aba **Configurações**. O payload também exige uma venda com valor maior que zero.

### O Android não inicia

Verifique se `adb` reconhece o dispositivo ou emulador e se o SDK Android está configurado. O comando `npm run android` precisa compilar código nativo e não funciona apenas com o Metro.

## Verificação de qualidade

Execute o lint configurado no projeto:

```bash
npm run lint
```
