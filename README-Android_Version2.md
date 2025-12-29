# Instruções Android — Projeto Jogo de Luta 3D com loja via WhatsApp

Resumo:
- O projeto abre o app WhatsApp nativo (quando instalado) usando um deep link; se o app não estiver instalado, usa o link https://wa.me/... (abre no navegador).
- Antes de abrir o WhatsApp, mostramos um modal de confirmação.
- Arquivos principais: `WhatsAppPurchase.cs`, `ShopManager.cs`, `PurchaseConfirmation.cs`.

Preparação do Unity para Android:
1. Instale suporte Android no Unity Hub (Android Build Support + SDK & NDK & OpenJDK).
2. Recomendo Unity 2020 LTS / 2021 / 2022 LTS. Testado em Editor no Windows/Mac e builds Android.

Configurações de Player:
1. File > Build Settings > Platform: Android > Switch Platform.
2. Player Settings:
   - Company Name / Product Name: preencha conforme desejar.
   - Other Settings:
     - Package Name (ex.: com.seunome.meugame).
     - Minimum API Level: API 21 (Android 5.0) ou superior.
     - Target API Level: escolha "Automatic (highest installed)" ou Android 31/32 conforme SDK.
     - Scripting Backend: IL2CPP recomendado (mas Mono funciona para testes).
   - Publishing Settings: configure Keystore para builds reais (release). Para testes, use Debug keystore automático.
3. Build System: use Gradle (default).

Montando a cena e UI (seleção rápida):
1. Crie cena "MainScene".
2. Player e Enemy: capsule + Rigidbody + Collider + scripts `FighterController`, `Health`. Layer “Player” e “Enemy”.
3. Canvas:
   - Painel da Loja (ex.: painel lateral) com um GameObject vazio `ItemsListParent` (Vertical Layout Group).
   - Crie um prefab `ItemButtonPrefab`: Button com um Text filho. Assign no ShopManager.
   - Adicione um GameObject `PurchaseConfirmationUI`:
     - Panel (panelRoot) com Text Title, Text Body, Button Confirm, Button Cancel.
     - Attach `PurchaseConfirmation` script e linkar referências.
   - No `ShopManager`, arraste `itemsListParent`, `itemButtonPrefab` e a referência `confirmationModal`.

Populando a loja:
- No GameObject com `ShopManager`, crie elementos `items` no Inspector:
  - id: "camisa_1", displayName: "Camisa Guerreira", price: 20, type: "roupa"
  - id: "espada_1", displayName: "Espada Curta", price: 50, type: "arma"

Testando no Editor:
- Clique em Play, abra a loja, clique em comprar -> deve abrir o modal. Confirmando, em Editor o Unity chamará Application.OpenURL, que abre um browser no seu computador com a URL wa.me (editor não tem WhatsApp nativo).

Testando em dispositivo Android:
1. Conecte o dispositivo via USB, ative Debug USB.
2. Build and Run no Unity (certifique-se de ter o dispositivo selecionado).
3. Ao tocar em comprar e confirmar, se o WhatsApp estiver instalado deve abrir a conversa com a mensagem pré-preenchida; caso contrário, abrirá o navegador na página wa.me.

Observações:
- O projeto não envia mensagens de forma automática pelo servidor — apenas abre a tela de conversação com texto já preenchido; o usuário precisa tocar em enviar. Isso evita necessidade de autenticação e uso de APIs privadas.
- Para operações monetárias automáticas/integração de pagamentos (IAP), é necessária integração com Google Play Billing e configuração de produtos no Console Play. Aqui foi implementada apenas a solicitação via WhatsApp conforme pedido.
- Se quiser, eu gero uma cena .unitypackage com a UI pronta (você importa direto no seu projeto). Diga se quer que eu gere o pacote e eu forneço instruções de importação.

Segurança e privacidade:
- Número inserido está hard-coded em `WhatsAppPurchase.cs`. Se preferir, posso expor via `ScriptableObject` de configuração ou carregar de um servidor seguro.