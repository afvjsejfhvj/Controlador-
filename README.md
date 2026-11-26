# Controle Touch — protótipo Android

Projeto nativo Android em Kotlin. A primeira versão inclui:
- detecção de dispositivos de entrada identificados pelo Android como gamepad/joystick;
- captura de um botão digital enquanto o app está aberto;
- gravação de coordenadas X/Y em pixels para esse botão;
- serviço de acessibilidade que filtra eventos de tecla e dispara um toque configurado.

## Abrir e compilar
1. Instale o Android Studio com Android SDK 35.
2. Abra esta pasta no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Conecte um Android, habilite a depuração USB e use Run; ou escolha Build > Build APK(s).

## Ativar
Depois de instalar, abra o app e vá em “Abrir configurações de acessibilidade”. Ative “Controle Touch - comandos do controle”. A ativação exige confirmação manual do usuário no Android.

## Limitações conhecidas do protótipo
- A captura do botão para cadastrar o mapeamento ocorre com o app em primeiro plano.
- A execução em outros apps depende de o Android encaminhar o botão como evento de tecla ao serviço de acessibilidade. Alguns fabricantes/controles podem não encaminhar todos os botões.
- O protótipo mapeia botões digitais para toques pontuais. Ainda não implementa analógicos, toque contínuo, arrastar, editor visual sobreposto, perfis por jogo ou identificação de mapeamentos independentes por controle.
- Coordenadas são pixels físicos da tela; confira resolução/orientação do aparelho.
- O serviço de acessibilidade tem permissões sensíveis. O código é local e não envia dados pela rede.

## Próximas etapas
Testar primeiro com o KKLUV no aparelho real; depois ampliar captura de eventos, editor visual, múltiplos dispositivos e eixos analógicos. Não há APK pré-compilado incluído: a compilação precisa ser feita no Android Studio/Gradle com SDK instalado.

## Gerar APK automaticamente pelo GitHub

1. Envie esta pasta para um repositório GitHub (branch `main`).
2. Abra a aba **Actions** do repositório.
3. Selecione **Build Android APK** e clique em **Run workflow** (ou aguarde o build após enviar um commit para `main`).
4. Quando terminar, abra a execução e baixe o artefato **ControleTouch-debug-apk**.
5. Extraia o ZIP do artefato e instale `app-debug.apk` no Android.

O APK gerado é de depuração e não é assinado para publicação na Play Store.
