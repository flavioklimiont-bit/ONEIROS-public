# ONEIROS 0.1 · Demonstração offline
Abra ONEIROS.html em um navegador que permita arquivos locais e JavaScript. Sem servidor ou dependências para o app. Use apenas dados fictícios. Se o ambiente bloquear arquivos locais, respeite a restrição.

Abra um dos oito exemplos, gere uma reflexão, avalie, edite ou exclua. Em Padrões, escolha o período. Etiquetas idênticas, em minúsculas e sem espaços nas pontas, contam uma vez por sonho. Exibimos recorrências a partir de cinco registros e duas ocorrências por etiqueta. Em Ajustes exporte JSON, apague os dados ou restaure os exemplos.

Perfil único sem autenticação. localStorage sem criptografia, dependente do navegador e do caminho. Sem IA, RAG, verificação científica, avaliação clínica, detecção de crise ou validação jurídica. As perguntas vêm de modelos de texto fixos. Abaixo de cinco palavras o app pede detalhes. Esses limites são escolhas de demonstração.

## Testes executados
Na pasta do projeto, python3 teste.py usa Playwright e Chromium já disponíveis no ambiente. O Chromium gerenciado bloqueou file://. O teste intercepta a navegação no próprio Playwright e entrega o HTML em memória, offline. Nenhum servidor é iniciado. Aprovado em 1360×960 e 390×844. Testa registro, validação de espaços, escape de HTML, reflexão, feedback, recarga, busca, edição, remoção, padrões, filtro, exportação, exclusão e restauração. Gera capturas da página inicial. Sem medição de cobertura, auditoria de segurança ou certificação de acessibilidade.
