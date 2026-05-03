**Relatório de Sessão – Verbos REST API – SmartTest Maker**

Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)

Informações da Sessão
02 de maio de 2026 | Professor Mentor | Teste de API

Test Charter
Explore as requisições HTTP da API REST do SmartTest Maker, avaliando os diferentes endpoints disponíveis.
Aplicar a heurística VADER, focando na validação do comportamento esperado para cada verbo HTTP.
Objetivo: Descobrir se os verbos utilizados estão corretos e se cada endpoint responde exclusivamente ao verbo indicado.

Tamanho da Sessão
60 minutos

**Notas**

(I) Consegui registrar um usuário utilizando HTTP POST em [/auth/register](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo POST.

(I) Consegui realizar login utilizando HTTP POST em [/auth/login](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo POST.

(I) Consegui criar um projeto utilizando HTTP POST em [/projects](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo POST.

(I) Consegui consultar a lista de projetos utilizando HTTP GET em [/projects](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo GET.

(I) Consegui renomear um projeto utilizando HTTP PUT em [/projects/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo PUT.

(I) Consegui remover um projeto utilizando HTTP DELETE em [/projects/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo DELETE.

(I) Consegui gerar um caso de teste utilizando HTTP POST em /generate-tests. Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo POST.

(I) Consegui consultar casos de teste utilizando HTTP GET em [/test-cases](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo GET.

(I) Consegui atualizar um caso de teste utilizando HTTP PUT em [/test-cases/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo PUT.

(I) Consegui remover um caso de teste utilizando HTTP DELETE em [/test-cases/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html). Os demais verbos HTTP foram testados e não apresentaram funcionalidade para essa operação, confirmando que o endpoint responde exclusivamente ao verbo DELETE.

(I) Consegui criar, consultar, atualizar e remover relatórios de sessão nos endpoints [/session-reports](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) e [/session-reports/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html), com os verbos POST, GET, PUT e DELETE respectivamente, cada um respondendo exclusivamente ao verbo indicado.

(I) Consegui criar, consultar, atualizar e remover condições de teste nos endpoints [/test-conditions](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) e [/test-conditions/:id](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html), com os verbos POST, GET, PUT e DELETE respectivamente, cada um respondendo exclusivamente ao verbo indicado.

(R) Identifiquei um risco: não há validação de formato de e-mail no frontend durante o registro, permitindo que e-mails malformados sejam submetidos antes da validação do backend.

(R) Identifiquei um risco: o token JWT é armazenado no [localStorage](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html), o que pode expô-lo a ataques XSS em ambientes de produção sem política de segurança de conteúdo (CSP) configurada.

(R) Identifiquei um risco: endpoints de remoção (DELETE) não exigem confirmação no backend — a proteção está apenas na UI — o que pode causar exclusão acidental de dados ao acessar diretamente via API.

(*) Podem ser (I)nformações ou (R)iscos.

**Defeitos**

(Nenhum defeito identificado durante esta sessão)

**Perguntas**

O sistema deveria implementar refresh token para evitar que o usuário seja desconectado após 8 horas em sessões longas?

É necessário implementar controle de papéis (roles) para separar permissões entre instrutores e alunos?

A API deveria retornar erro 404 explícito ao tentar excluir um artefato inexistente, em vez de retornar [{ ok: true }](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) silenciosamente?

Deveríamos limitar o número de projetos por usuário para evitar acúmulo excessivo de dados?