## 🗂️ Estrutura de Arquivos

```bash
Eco-bot/
├── classes/                     # Núcleo da lógica do chatbot
│   ├── chatbot.py                # Lógica principal do chatbot
│   ├── chatbot_analytics.py      # Coleta estatísticas e relatórios
│   ├── chatbot_frequent_questions.py # Extrai perguntas frequentes
│   ├── chatbot_memory.py         # Persistência de aprendizado e histórico
│   └── chatbot_report.py         # Geração de relatórios consolidados
│
├── interface/                    # (reservado para interface do usuário)
│
├── responses/                    # Armazenamento de dados
│   ├── history.txt               # Histórico salvo das conversas
│   ├── learning_responses.json   # Respostas aprendidas dinamicamente
│   ├── questions.json            # Perguntas e respostas pré-definidas
│   └── relatorio.txt             # Saída consolidada de relatórios
│
├── app.py                        # Interface principal (versão web/Streamlit)
├── helpers.py                    # Funções auxiliares gerais
├── LICENSE                       # Licença do projeto (MIT)
├── main.py                       # Versão CLI (terminal) do chatbot
├── requirements.txt              
└── README.md                     # Documentação inicial do projeto

```


# Arquitetura do Eco-Bot

## Visão Geral
O Eco-Bot segue uma arquitetura em camadas simples:

- **Interface CLI**: `main.py`
- **Serviços / Lógica de domínio**: classes dentro de `classes/`
- **Suporte utilitário**: `helpers.py`
- **Dados e persistência**: arquivos no diretório `responses/`

---

## Fluxo Principal
1. A execução inicia em **`main.py`**.  
2. O sistema chama **`helpers.get_personality()`**, que retorna uma tupla contendo `(nome, respostas, keywords)`.  
3. Em seguida, instancia **`classes.chatbot.ChatBot`**, que abre a sessão via **`classes.chatbot_memory.ChatBotMemory.start_session`**.  
4. O loop principal de interação processa os comandos:  
   - **Troca de personalidade** → reinicializa o `ChatBot`.  
   - **Comando de saída** → gera métricas com `classes.chatbot_analytics.ChatBotAnalytics` e relatório via `classes.chatbot_report.ChatBotReport.generate_report`.  
   - **Caso comum** → `classes.chatbot.ChatBot.reply` responde ao usuário.  
5. Cada interação é registrada no arquivo **`history.txt`**.  

---

## Diretórios
- **`classes/`**: núcleo da lógica.  
- **`responses/`**: armazenamento (histórico, aprendizado, base de perguntas).  
- **`helpers.py`**: configurações e utilidades.  
- **`main.py`**: interface via terminal.  

---

## Classes

### `classes.chatbot.ChatBot`
Responsável por orquestrar a seleção de respostas.  
- **`__init__`**: inicia personalidade e sessão (dependente de `ChatBotMemory`).  
- **`reply`**: pipeline de resposta → *match exato → busca por keywords → aprendizado prévio → modo learning*.  
- **`learning`**: coleta respostas do usuário e salva em `learning_responses.json`.  

---

### `classes.chatbot_memory.ChatBotMemory`
Responsável por persistir histórico e cabeçalhos de sessão.  
- `history_file_path` – caminho centralizado do histórico.  
- `history` – retorna as últimas interações.  
- `start_session` – inicia uma sessão.  
- `log_interaction` – registra interações.  

---

### `classes.chatbot_analytics.ChatBotAnalytics`
Responsável por gerar métricas derivadas do histórico.  
- `interaction_count` – número de interações.  
- `most_asked_questions` – perguntas mais frequentes.  
- `count_personalities_usages` – uso das personalidades.  

---

### `classes.chatbot_frequent_questions.ChatbotFrequentQuestions`
Responsável por extrair perguntas frequentes com base no histórico.  
- `get_frequent_questions` – retorna lista de perguntas comuns.  

---

### `classes.chatbot_report.ChatBotReport`
Responsável por gerar relatório textual consolidado.  
- `generate_report` – exporta resumo final da sessão.  

---

## Utilidades (helpers)
- `helpers.loading_responses_personality` – monta dicionário de respostas por estilo.  
- `helpers.get_personality` – interface de escolha da personalidade.  
- `helpers.loading_learning_responses` – carrega respostas aprendidas.  
- `helpers.last5_interactions` – exibe histórico recente.  

---

## Arquivos de Dados
- **`questions.json`** – base estruturada (keywords + variações por tom).  
- **`learning_responses.json`** – respostas incrementadas durante o uso.  
- **`history.txt`** – log cronológico.  
- **`relatorio.txt`** – relatório gerado pelo `ChatBotReport`.  

---

## Estratégia de Resposta
A ordem de execução do método **`ChatBot.reply`** segue:  
1. Match exato da pergunta.  
2. Busca por keywords.  
3. Respostas aprendidas.  
4. Modo de aprendizado interativo.  

---

## Extensão (Sugestões Futuras)
- Adicionar normalização de entrada (acentos, *stemming*) antes da busca por keywords.  
- Criar cache leve para métricas (`ChatBotAnalytics`).  
- Desenvolver interface web, reaproveitando as mesmas classes da versão CLI.  

---

## Sequência Simplificada
Fluxo da interação:

`Input do usuário` → `ChatBot.reply` (seleção de resposta) → `ChatBotMemory.log_interaction` (registro) → atualização de `learning_responses.json`
