# ONEIROS · Relatório de verificação
Chromium 156.0.8078.79, Playwright, perfis temporários sem dados de usuário. O teste usa HTTP em 127.0.0.1 com porta aleatória e bloqueia outras rotas. Encerra o servidor ao terminar. Execute python3 verificar.py na pasta do HTML com as dependências já disponíveis. O arquivo resultado.json contém a última execução.

## Resultado
69 verificações agrupadas em cada uma das três larguras, 207 aprovações. A bateria anterior teste.py também passou em 1360 e 390. A primeira execução encontrou perda do filtro e cinco falhas de foco na navegação, edição, gravação e reflexão. Corrigidas. Um seletor ambíguo da automação interrompeu a primeira execução. A bateria final distingue o menu do atalho.
As colunas móveis usam emulação de toque e largura. Alguns controles usam clique ou comandos de formulário do Playwright. Confirmações nativas foram aceitas e dispensadas via API do navegador. A automação não inspeciona a aparência dessas caixas, nem prova acessibilidade completa. Os limites dos campos foram verificados por atributos e preenchimento, com tentativa de excesso no título.

## Limites
Diário, busca, exportação e contagens funcionam localmente. Reflexão por regras, biblioteca estática sem verificação e histórico por etiquetas. Sem contas, criptografia, IA generativa, RAG ou avaliação clínica. Sem testes em dispositivos físicos, outros navegadores, perfil pessoal ou URL externa. A persistência foi medida após recarregar no mesmo contexto.

| Verificação | 390×844 | 1360×960 | 320×640 |
|---|---|---|---|
| Início · 3 recentes e totais | Passou | Passou | Passou |
| Início · largura | Passou | Passou | Passou |
| Teclado · primeiro Tab | Passou | Passou | Passou |
| Diário · Enter | Passou | Passou | Passou |
| Teclado · foco após navegar | Passou | Passou | Passou |
| Diário · largura | Passou | Passou | Passou |
| Ver todos | Passou | Passou | Passou |
| Detalhes · 8 cartões | Passou | Passou | Passou |
| Detalhes · X, Esc e retorno | Passou | Passou | Passou |
| Edição · foco ao abrir | Passou | Passou | Passou |
| Edição · Esc descarta | Passou | Passou | Passou |
| Novo · X descarta, reabre limpo | Passou | Passou | Passou |
| Novo · largura | Passou | Passou | Passou |
| Teclado · modal mantém foco | Passou | Passou | Passou |
| Validação · vazio e espaços | Passou | Passou | Passou |
| Validação · data vazia e futura | Passou | Passou | Passou |
| Validação · limites dos campos | Passou | Passou | Passou |
| Intensidade · mínimo | Passou | Passou | Passou |
| Intensidade · máximo | Passou | Passou | Passou |
| Criar · texto literal e campos | Passou | Passou | Passou |
| Detalhes · largura | Passou | Passou | Passou |
| Teclado · retorno após salvar | Passou | Passou | Passou |
| Busca · texto, título, emoção, etiquetas e zero | Passou | Passou | Passou |
| Reflexão · contexto e emoção | Passou | Passou | Passou |
| Reflexão · foco visível | Passou | Passou | Passou |
| Reflexão · largura | Passou | Passou | Passou |
| Feedback · Sim e Não | Passou | Passou | Passou |
| Diário · filtro após reflexão | Passou | Passou | Passou |
| Teclado · retorno após reflexão | Passou | Passou | Passou |
| Persistência · contadores | Passou | Passou | Passou |
| Persistência · reflexão e feedback | Passou | Passou | Passou |
| Remover reflexão | Passou | Passou | Passou |
| Editar · largura | Passou | Passou | Passou |
| Editar · dados anteriores | Passou | Passou | Passou |
| Editar · X cancela | Passou | Passou | Passou |
| Editar · título automático e invalidação | Passou | Passou | Passou |
| Reflexão · insuficiência | Passou | Passou | Passou |
| Excluir · cancelar | Passou | Passou | Passou |
| Padrões · largura | Passou | Passou | Passou |
| Gráficos · etiquetas sem duplicação | Passou | Passou | Passou |
| Gráficos · intensidade | Passou | Passou | Passou |
| Gráficos · períodos | Passou | Passou | Passou |
| Biblioteca · largura | Passou | Passou | Passou |
| Biblioteca · 4 fichas pendentes | Passou | Passou | Passou |
| Ajustes · largura | Passou | Passou | Passou |
| JSON · conteúdo após editar | Passou | Passou | Passou |
| Ajustes · dois cancelamentos | Passou | Passou | Passou |
| Excluir · confirmar | Passou | Passou | Passou |
| Persistência · exclusão | Passou | Passou | Passou |
| Início vazio | Passou | Passou | Passou |
| Padrões · amostra pequena | Passou | Passou | Passou |
| JSON vazio | Passou | Passou | Passou |
| Restaurar · persistência | Passou | Passou | Passou |
| Gráficos · contagens das emoções | Passou | Passou | Passou |
| Teclado · alcançar Novo sonho | Passou | Passou | Passou |
| Teclado · abrir pelo espaço | Passou | Passou | Passou |
| Teclado · alcançar Salvar | Passou | Passou | Passou |
| Teclado · salvar e fechar focado | Passou | Passou | Passou |
| Teclado · reflexão sem contexto ou emoção | Passou | Passou | Passou |
| Teclado · avaliar reflexão | Passou | Passou | Passou |
| Teclado · Esc após avaliação | Passou | Passou | Passou |
| Campos longos · largura | Passou | Passou | Passou |
| Campos longos · persistência no detalhe | Passou | Passou | Passou |
| Diário com título longo · largura | Passou | Passou | Passou |
| Exportação · limites | Passou | Passou | Passou |
| Armazenamento bloqueado · aviso | Passou | Passou | Passou |
| Modo em memória · criar | Passou | Passou | Passou |
| Modo em memória · recarga | Passou | Passou | Passou |
| Sem erros JS | Passou | Passou | Passou |

SHA-256 do HTML testado: 6300899e8e3e3afd4d1b36dd95199fdefe17c4abd008bdd407ba7b4706eb6c3a
