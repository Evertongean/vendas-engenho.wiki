# Build Android

O projeto possui configuração para desenvolvimento nativo e para geração de APK de distribuição interna. Esta página descreve os comandos disponíveis, sem afirmar que um artefato específico já foi gerado ou testado.

## Por que uma build nativa é necessária

O aplicativo integra `expo-speech-recognition`. Como esse pacote inclui código nativo e permissões de microfone, o recurso de voz não funciona no Expo Go. É necessário gerar um binário que incorpore os plugins declarados em `app.json`.

## Development Build local

Na pasta do aplicativo:

```bash
cd Front/venda-engenho
npm install
npm run android
```

`npm run android` executa `expo run:android`, compila o projeto nativo e o instala em um emulador ou dispositivo conectado. O processo requer Android SDK, ambiente Java compatível e um destino visível pelo `adb`.

Depois da instalação, inicie o servidor de desenvolvimento:

```bash
npx expo start --dev-client
```

A Development Build contém ferramentas de desenvolvimento e depende do Metro para carregar o JavaScript durante esse fluxo.

## Development Build com EAS

O perfil `development` de `eas.json` define `developmentClient: true` e distribuição interna. Ele pode ser solicitado com:

```bash
npx eas-cli@latest build --platform android --profile development
```

Esse caminho exige autenticação na Expo e acesso ao projeto EAS configurado.

## APK standalone de preview

O perfil `preview` está configurado com distribuição interna e `buildType: apk`. Para solicitar a build:

```bash
cd Front/venda-engenho
npx eas-cli@latest build --platform android --profile preview
```

O APK de preview é um binário instalável destinado a validação e distribuição interna. Diferentemente da Development Build em uso com o Metro, ele inclui o bundle do aplicativo e pode abrir de forma independente.

## Comparação

| Fluxo | Objetivo | Metro durante o uso | Saída esperada |
| --- | --- | --- | --- |
| `npm run android` | Desenvolvimento local | Sim | Aplicativo nativo local |
| EAS `development` | Development Build distribuível | Sim | Cliente de desenvolvimento |
| EAS `preview` | Teste e distribuição interna | Não | APK standalone |
| EAS `production` | Preparação para produção | Não | Formato definido pelo EAS/loja |

O perfil `production` apenas habilita incremento automático de versão na configuração atual; ele não declara `buildType: apk`.

## Configuração relevante

O `app.json` define:

- pacote Android `com.everton5gem.vendaengenho`;
- permissão `android.permission.RECORD_AUDIO`;
- plugins de Expo Router, splash screen e reconhecimento de fala;
- ícone adaptativo e orientação retrato;
- identificador do projeto EAS.

O `eas.json` exige EAS CLI `>= 24.0.0` e usa a versão do aplicativo gerenciada remotamente.

## Antes de distribuir

Valide em um dispositivo real os fluxos de venda, persistência, PIX, tema, permissões e reconhecimento de fala. A presença das configurações de build não substitui testes funcionais do artefato gerado.
