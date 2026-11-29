# Arquitetura do Aplicativo "Diário Emocional"

Este documento detalha a arquitetura do projeto **Diário Emocional**, desenvolvido com **Kotlin Multiplatform (KMP)** e **Compose Multiplatform** (Android e Desktop). A estrutura segue os princípios da **Clean Architecture** e do fluxo unidirecional de dados (**Unidirectional Data Flow - UDF**).

---

## 1. Diagrama das Camadas

A aplicação é dividida em três camadas principais dentro da pasta `commonMain`:

```mermaid
graph TD
    subgraph Apresentacao["Camada de Apresentação (UI)"]
        Screen["Composables Screens"]
        ViewModel["ViewModels"]
        UiState["UiState + EstadoTela"]
    end

    subgraph Dominio["Camada de Domínio (Domain)"]
        Model["Modelos de Domínio"]
        RepoInterface["Interfaces dos Repositórios"]
    end

    subgraph Dados["Camada de Dados (Data)"]
        RepoImpl["Implementações dos Repositórios"]
        Cache["Cache Local DataStore"]
        Remote["Ktor HTTP Client"]
        DTO["DTOs e Mappers"]
    end

    subgraph Infraestrutura["Infraestrutura Externa"]
        Supabase[("Supabase REST API")]
    end

    Screen --> ViewModel
    ViewModel --> RepoInterface
    RepoImpl -.-> RepoInterface
    RepoImpl --> Remote
    RepoImpl --> Cache
    Remote --> Supabase
    Remote --> DTO
    DTO --> Model
```

---

## 2. O Caminho de um Dado: Do Backend até a Tela

Abaixo está o fluxo completo que um dado (ex: a lista de **Relatos**) percorre desde a API externa até a renderização na interface do usuário:

```mermaid
sequenceDiagram
    autonumber
    participant Backend as Supabase REST API
    participant Ktor as Ktor HTTP Client
    participant DTO as DTOs e Mappers
    participant Repo as RelatoRepositoryComCache
    participant VM as RelatosViewModel
    participant UI as RelatosScreen

    UI->>VM: Tela aberta (carregar)
    VM->>VM: Emite EstadoTela.Carregando
    VM->>Repo: buscarRelatos()
    Repo->>Ktor: GET /rest/v1/relatos
    Ktor->>Backend: HTTP Request
    Backend-->>Ktor: 200 OK (JSON)
    Ktor-->>DTO: Deserialização com kotlinx.serialization
    DTO->>Repo: Converte DTO para modelo Relato
    Repo->>Repo: Salva cópia atualizada no DataStore
    Repo-->>VM: Retorna Listagem(relatos, doCache = false)
    VM->>VM: Emite EstadoTela.Sucesso(relatos)
    VM-->>UI: collectAsStateWithLifecycle() atualiza
    UI->>UI: Renderiza RelatosLayout
```

### Detalhamento dos Passos:

1. **Requisição HTTP (Ktor Client):** O repositório (`RelatoRepositoryImpl`) faz uma requisição `GET` para a API REST do Supabase usando o **Ktor Client**.
2. **Deserialização (DTOs):** O JSON retornado é convertido para objetos **DTO** (`RelatoDto`) anotados com `@Serializable` usando `kotlinx.serialization`.
3. **Mapeamento para Domínio (`paraDominio()`):** O DTO é convertido em um modelo puro da camada de domínio (`Relato`), desacoplando a camada de UI das estruturas da API.
4. **Cache Local (DataStore):** Caso a chamada à rede tenha sucesso, uma cópia dos dados é persistida no **DataStore** local. Em caso de falha de conexão (`Falha.SemConexao`), o repositório (`RelatoRepositoryComCache`) recupera a última cópia salva do DataStore e retorna a listagem marcada com `doCache = true`.
5. **Gerenciamento no ViewModel:** O `RelatosViewModel` intercepta o resultado dentro do `viewModelScope` e atualiza o seu `MutableStateFlow` privado para o estado correspondente (`EstadoTela.Sucesso`, `EstadoTela.Vazio` ou `EstadoTela.Erro`).
6. **Renderização Declarativa na UI:** A tela (`RelatosScreen`) observa o `StateFlow` com `collectAsStateWithLifecycle()` e reage de forma reativa e exaustiva via expressão `when`.

---

## 3. Justificativa do Gerenciamento de Estado
Para o gerenciamento de estado da aplicação, adotamos o padrão Unidirectional Data Flow (UDF) com MVI, utilizando StateFlow e a interface selada EstadoTela. 

As interfaces seladas garantem uma representação finita e exaustiva dos quatro estados possíveis da interface (Carregando, Vazio, Sucesso e Erro), o que obriga o compilador do Kotlin a exigir o tratamento completo de todos os cenários na tela por meio de uma expressão when sem bloco else, eliminando comportamentos inesperados como telas em branco ou spinners infinitos. Além disso, o estado mutável MutableStateFlow permanece estritamente privado dentro do ViewModel, enquanto a interface do usuário tem acesso apenas a uma versão imutável de leitura em StateFlow, assegurando que o ViewModel atue como a única fonte da verdade. 

Por fim, a observação do fluxo na interface é feita utilizando collectAsStateWithLifecycle(), que respeita o ciclo de vida da plataforma e pausa automaticamente a coleta de dados quando o aplicativo entra em segundo plano ou a tela fica inativa, otimizando o consumo de CPU e bateria, além de prevenir vazamentos de memória.

---

## 4. Persistência Local: DataStore

Entre **DataStore**, **Room** e **SQLDelight**, escolhemos o **DataStore** para guardar os dados no aparelho.

O Supabase já é o banco principal do aplicativo. No aparelho, precisamos apenas guardar o último retorno das quatro listas (relatos, avaliações, pensamentos e higiene do sono) para exibir quando não houver conexão. Room e SQLDelight exigiriam criação de tabelas, migrações e configuração extra por plataforma para algo que não precisa de consultas SQL locais.

Com o DataStore, reaproveitamos os mesmos DTOs com `kotlinx.serialization` já usados na API, gravamos de forma assíncrona e rodamos o mesmo código no Android e no Desktop. Se no futuro precisarmos de buscas locais ou fila de escrita offline, basta trocar a implementação atrás das interfaces de cache.
