# n8n-bot-alimeta-o-telegram
📊 Bot de Extração de Relatórios (Telegram → Google Sheets)
Automação de entrada de dados que utiliza Inteligência Artificial para interpretar relatórios de vendas enviados via Telegram e organizá-los dinamicamente em planilhas.

🎯 O Problema
Vendedores e colaboradores frequentemente enviam seus relatórios de vendas e metas diárias através de mensagens de texto no Telegram. Pegar essas informações desestruturadas e preencher manualmente as células corretas no Google Sheets é um processo lento e sujeito a erros humanos.

⚙️ Arquitetura e Tecnologias
n8n: Orquestração do fluxo de ponta a ponta.

Telegram Bot API: Recebimento das mensagens e envio de notificações de sucesso.

OpenAI (GPT-4o-mini via LangChain): Extração estruturada de dados. O modelo foi instruído com um prompt de sistema rigoroso para devolver as informações em um formato JSON válido, ignorando produtos zerados ou não preenchidos.

JavaScript (Node.js): Manipulação de objetos JSON complexos e criação dinâmica de chaves de mapeamento.

Google Sheets: Banco de dados final, com roteamento condicional (Switch) entre as abas "PRIME" e "VAREJO".

💡 Destaques Técnicos do Projeto
Estruturação Forçada com LLM: Utilização de modelos de linguagem não apenas para gerar texto, mas como "tradutores de dados", transformando linguagem natural em arrays de objetos JSON perfeitamente tipados.

Mapeamento Dinâmico de Colunas: Como os relatórios variam o dia (ex: "DIA 12", "DIA 15"), desenvolvi um script JavaScript nativo no n8n que "fareja" o JSON da IA, extrai os valores e reconstrói o pacote de dados no formato exato exigido pelas colunas do Google Sheets.

📸 Visão Geral do Fluxo
<img width="1466" height="566" alt="image" src="https://github.com/user-attachments/assets/2e853d22-2ee5-4292-8a1d-34cb61805a0b" />

