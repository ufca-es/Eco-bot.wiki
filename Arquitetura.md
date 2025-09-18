Arquitetura

Tipo: Aplicação de console (CLI) em Python.
Componentes principais:
Núcleo do bot: seleção de personalidade, motor de resposta e aprendizado.
Persistência: histórico de interações em arquivo texto.
Dados: base de perguntas/respostas com palavras‑chave e respostas aprendidas.
Analytics: contagem de interações, pergunta mais frequente e uso por personalidade.
Padrões de I/O:
Entrada: teclado (input) para perguntas e confirmação de aprendizado.
Saída: console (prints) e arquivos em Ecobot/responses.
Estrutura do Projeto

c:\Users\neto8\Eco-bot-1\
Ecobot\
[main.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[helpers.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
classes\
[chatbot.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[chatbot_memory.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[chatbot_analytics.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[chatbot_report.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[chatbot_frequent_questions.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
responses\
[questions.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[learning_responses.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[history.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
[relatorio.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
.idea\ (configuração de IDE)
LICENSE
Explicação das pastas principais

Ecobot/: raiz do código da aplicação.
Ecobot/classes/: classes do domínio (bot, memória e analytics).
Ecobot/responses/: arquivos de dados e saídas geradas (Q&A base, histórico, relatório e aprendizado).
Ecobot/helpers.py: utilitários de carregamento de dados e seleção de personalidade.
.idea/: metadados de projeto da IDE (não afeta a execução).
O que cada arquivo faz (resumidamente)

[main.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Orquestra o ciclo da aplicação (boas‑vindas, sugestões, loop de perguntas, troca de personalidade, saída e relatório).
[helpers.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
loading_responses_personality(): carrega [questions.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) e monta dicionários por personalidade/keywords.
get_personality(): prompt para escolher a personalidade (engraçada/formal/rude).
loading_learning_responses(): carrega respostas aprendidas (learning_responses.json).
last5_interactions(): imprime últimas 5 interações do histórico.
[chatbot.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
ChatBot: motor de resposta.
reply(): tenta responder por ordem de prioridade: match exato > keywords > respostas aprendidas > modo aprendizado.
learning(): solicita ao usuário uma resposta, salva em [learning_responses.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) e loga no histórico.
Integra com ChatBotMemory para iniciar sessão e registrar interações.
[chatbot_memory.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
ChatBotMemory: gerencia histórico em responses/history.txt.
start_session(): registra cabeçalho de sessão com timestamp e persona.
log_interaction(): salva linha com timestamp, persona, pergunta e resposta.
history(): lê últimas N interações.
[chatbot_analytics.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
ChatbotAnalytics: estatísticas básicas.
interaction_count: total de linhas relevantes no histórico.
most_asked_questions: inferência da pergunta mais frequente (com filtros).
count_personalities_usages: quantas sessões por persona.
generate_report(): escreve relatório em responses/relatorio.txt.
get_frequent_questions(top_n): sugere perguntas com base no histórico (top N).
[chatbot_report.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Placeholder para lógicas futuras de relatório (vazio).
[chatbot_frequent_questions.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Placeholder para funções de FAQ (vazio).
[questions.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Base canônica de perguntas: keywords e listas de respostas por personalidade.
[learning_responses.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Banco incremental de conhecimento aprendido pelo usuário (criado dinamicamente).
[history.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Log de sessões e interações.
[relatorio.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Relatório de analytics gerado ao encerrar.
LICENSE
Licença MIT do projeto.
Fluxo geral de funcionamento

Início

[main.py](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) chama get_personality() e cria ChatBot(nome, respostas, keywords).
ChatBotMemory.start_session() registra a sessão.
helpers.last5_interactions() imprime interações recentes (se houver).
ChatbotAnalytics.get_frequent_questions() sugere perguntas populares.
Loop de interação

Usuário digita a pergunta.
Se conter gatilhos de troca de personalidade, volta ao passo de seleção.
Se conter gatilhos de saída, imprime mensagem de despedida, mostra estatísticas (str do Analytics), gera relatório e encerra.
Resposta do bot (ChatBot.reply)

Tenta: a) Match exato em questions.json. b) Match por keywords associadas às perguntas base. c) Busca em [learning_responses.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (respostas aprendidas anteriormente). d) Caso todas falhem, ativa learning(): pede resposta ao usuário, salva e confirma aprendizado.
Registra a interação no histórico via ChatBotMemory.log_interaction().
Persistência e relatórios

[history.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) acumula sessões e interações.
[learning_responses.json](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) cresce conforme o usuário ensina novas respostas.
[relatorio.txt](vscode-file://vscode-app/c:/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) é gerado no encerramento com métricas básicas.