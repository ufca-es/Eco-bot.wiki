## 🗂️ Estrutura de Arquivos

```bash
📦 Ecobot
├── 📂 chatbot_data
│   ├── 🕓 history.txt                # Histórico das interações anteriores
│   ├── 🧠 learning_responses.json    # Base de conhecimento aprendida pelo bot
│   ├── ❓ questions.json              # Perguntas e respostas predefinidas
│   └── 📄 relatorio.txt              # Relatório final da sessão do usuário
│
├── 🧩 classes
│   ├── 📊 chatbot_analytics.py        # Coleta estatísticas de uso do EcoBot
│   ├── 💬 chatbot_frequent_questions.py # Gerencia perguntas mais frequentes
│   ├── 🧠 chatbot_learning.py         # Sistema de aprendizado (modo ensinar)
│   ├── 🧾 chatbot_memory.py           # Armazena e lê o histórico de conversas
│   ├── 🤖 chatbot.py                  # Classe principal do chatbot
│   ├── 💭 chatbot_reply.py            # Define respostas por personalidade
│   ├── 📃 chatbot_report.py           # Gera relatório detalhado de interações
│   └── ⚙️ __init__.py                # Indica módulo Python
│
├── 🧰 helpers.py                      # Funções auxiliares e utilitárias
├── 🚀 main.py                         # Arquivo principal para execução no terminal
├── 📋 requirements.txt                # Dependências do projeto
│
├── 🧪 test
│   └── 🧩 test_reply.py               # Testa respostas conforme personalidade
│
└── 📘 README.md                       # Documentação principal do projeto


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
Representa um estilo de resposta (personalidade) do chatbot, adaptado para interfaces web.
- `__init__` – Construtor que repassa os dados de personalidade (`data`) para a classe pai `ChatBotReply`.
- **(Herança)** – Herda toda a lógica de processamento, resposta (`reply`), normalização (`normalize`) e memória da classe `ChatBotReply`.

---

### `classes.chatbot_reply.ChatBotReply`
Responsável por processar a entrada, normalizar o texto e encontrar a melhor resposta.
- `stop_words` – Conjunto de palavras (artigos, preposições, etc.) ignoradas na normalização.
- `name` – O nome do chatbot, usado nos logs e na resposta final.
- `responses` – Dicionário principal com os pares de perguntas e respostas.
- `keywords` – Dicionário de palavras-chave para correspondência secundária de respostas.
- `memory` – Instância da `ChatBotMemory` para registrar o histórico da sessão.
- `remove_punctuation` – Método estático que remove pontuação do texto.
- `remove_accents` – Método estático que remove acentos do texto.
- `remove_stop_words` – Remove as `stop_words` de uma lista de palavras.
- `normalize` – Executa a pipeline completa de limpeza e normalização do texto.
- `reply` – Método principal que encontra a resposta (via fuzzy match ou keywords) ou ativa o aprendizado.

---

### `classes.chatbot_learning.ChatBotLearning`
Responsável por coletar e persistir novas respostas quando o bot não sabe responder.
- `name` – O nome do chatbot, usado para logs e interação.
- `memory` – Instância da `ChatBotMemory` para registrar o processo de aprendizado.
- `path` – Caminho centralizado do arquivo JSON (`learning_responses.json`) onde as respostas aprendidas são salvas.
- `learning` – Método que ativa o modo de aprendizado, solicita a resposta ao usuário e a salva no arquivo JSON.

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
