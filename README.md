# Diario Emocional
Um sistema que desenvolve seu emocional junto com você.

## 1. Proposta do projeto
Para descobrir as funcionalidades e justificativas das escolhas de tecnologia, acesse o link: 

https://github.com/dev-academico/DiarioEmocional/blob/main/docs/proposta.md

## 2. Pré-requisitos
- Versão Java:  JDK 17+ (Java 17)
- IDE: Android Studio Versão 2024.1 ou superior (com o Android SDK 36 e Android Emulator configurados)
- Git (para clonar o repositório)

## 3. Tecnologias utilizadas
- Kotlin Multiplatform (Android & Desktop JVM)
- Compose Multiplatform (Material 3)
- Jetpack Navigation Compose com rotas tipadas (@Serializable)
- Ktor Client (REST API)
- Supabase 
- DataStore Preferences com Okio (Cache offline)
- kotlinx.serialization & kotlinx.coroutines
- StateFlow & collectAsStateWithLifecycle()
- Turbine & kotlinx-coroutines-test
- Compose UI Test (runComposeUiTest)
- Ktlint & Detekt
- GitHub Actions (CI)

## 3. Como apontar para o backend?
O aplicativo utiliza o **Ktor Client** para se comunicar dinamicamente com a API REST do S
### Estrutura do Banco no Backend (Supabase)
Se você for utilizar o seu próprio projeto Supabase, certifique-se de criar as 4 tabelas relacionais com acesso público de leitura e escrita (`select` / `insert`):
1. `relatos` (`id`, `titulo`, `data_registro`, `conteudo`)
2. `pensamentos` (`id`, `data_registro`, `situacao`, `pensamentos_imagens`, `emocoes_sentimentos`, `comportamentos_reacoes`)
3. `avaliacoes` (`id`, `data_registro`, `intensidade`, `descricao`, `gatilhos`)
4. `higiene_sono` (`id`, `data_registro`, `horario_dormiu`, `horario_acordou`, `qualidade`

### Como Redirecionar a Conexão Dinamicamente

#### No Desktop JVM:
O aplicativo verifica e lê dinamicamente as **variáveis de ambiente do sistema** no momento de inicializar (`System.getenv`):

* **Opção 1 (via Terminal PowerShell):**
  ```powershell
  $env:SUPABASE_URL="https://seu-projeto.supabase.co"
  $env:SUPABASE_ANON_KEY="sua-chave-anon-aqui"
  ```
* **Opção 2 (via Linux / macOS Bash):**
  ```powershell
  export SUPABASE_URL="https://seu-projeto.supabase.co"
  export SUPABASE_ANON_KEY="sua-chave-anon-aqui"
  ```
#### No Android:
Altere as constantes no arquivo shared/src/androidMain/kotlin/com/app/diario/data/remote/ApiConfig.android.kt:
```
actual object ApiConfig {
    actual val supabaseUrl: String = "https://seu-projeto.supabase.co"
    actual val supabaseAnonKey: String = "sua-chave-anon-aqui"
}
```
## 4. Como Rodar o Aplicativo e os Testes

### Rodar o Aplicativo:
• Desktop (JVM):
```
./gradlew :desktopApp:run
````

• Android (Emulador ou Dispositivo Conectado):
```
./gradlew :androidApp:installDebug
```

### Executar a Suíte de Testes:
• Testes de Unidade, ViewModel e Interface (Compose UI):
```
./gradlew :shared:desktopTest
```
• Linters e Análise Estática de Código (ktlint e detekt):
```
./gradlew ktlintCheck detekt
```
• Formatação Automática de Código:
```
./gradlew ktlintFormat
````
## 5. Demonstração de Deep Links (Sprint 1 - T5)
O aplicativo suporta deep links para navegação direta a registros individuais. Os esquemas estão declarados no `AndroidManifest.xml` e no grafo de navegação (`AppNavigation.kt`).

### Comandos de Teste via ADB:
- **Abrir Relato Individual:**
  ```powershell
  adb shell am start -a android.intent.action.VIEW -d "diario://relato/09-09-2026"
  ```
- **Abrir Pensamento Disfuncional Individual:**
  ```powershell
  adb shell am start -a android.intent.action.VIEW -d "diario://pensamento/09-09-2026"
  ```
- **Abrir Avaliação de Sentimento Individual:**
  ```powershell
  adb shell am start -a android.intent.action.VIEW -d "diario://avaliacao/2026-10-05"
  ```
- **Abrir Higiene do Sono Individual:**
  ```powershell
  adb shell am start -a android.intent.action.VIEW -d "diario://higiene-sono/2026-10-15"
  ```

## 6. Acessibilidade (Sprint 1 - T8)
Implementações para garantir suporte a leitores de tela (TalkBack) e diretrizes do Material 3:
- **Cabeçalhos (`heading()`):** Todos os títulos de tela utilizam marcação semântica de cabeçalho.
- **Independência do Botão de Voltar no Cabeçalho:** O componente `Cabecalho` **não** utiliza `mergeDescendants = true` para que o botão de voltar (`<-`) mantenha seu foco interativo independente no leitor de tela (TalkBack), permitindo que usuários com deficiência visual o acionem facilmente sem que ele seja fundido ao texto estático.
- **Agrupamento Semântico (`mergeDescendants = true`):** Aplicado estrategicamente em cartões de listagem (`CardSistema`) e componentes de detalhes (que contêm apenas textos informativos estáticos), unificando a leitura de título e data.
- **Contraste e Tema:** Suporte completo aos modos claro e escuro utilizando paletas de cores validadas (Emerald e Zinc).

## 7. Video de apresentação (Sprint 1)
https://youtu.be/lXQpVL2p2is?is=0zovS1DKr7hNfq07

## 8. Video de apresentação (Sprint 2)
https://youtu.be/DHawNdwHSRM?si=8MW2OSyyjYjSdd6B
