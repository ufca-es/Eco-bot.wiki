## 🗂️ Estrutura de Arquivos

```bash
📂 Ecobot/
├── 📂 classes/
│   ├── chatbot.py             # Lógica principal do chatbot
│   ├── chatbot_analytics.py   # Coleta estatísticas e relatórios
│   └── chatbot_memory.py      # Persistência de aprendizado e histórico
│
├── 📂 interface/
│   ├── file_utils.py          # Gerencia arquivos
│   ├── session_state.py       # Gerencia a memória da sessão
│   ├── ui_components.py       # Cuida da interface visual
│   └── handlers.py            # Manipula ações do usuário
│
├── 📂 responses/
│   ├── history.txt            # Histórico salvo das conversas
│   ├── learning_responses.json # Respostas aprendidas dinamicamente
│   └── questions.json         # Perguntas e respostas pré-definidas
│
├── helpers.py                 # Funções auxiliares gerais
├── main.py                    # Versão CLI (terminal) do chatbot
└── app.py                     # Interface principal com Streamlit
```