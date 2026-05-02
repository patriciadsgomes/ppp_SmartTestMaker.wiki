**Regras de Negócio — SmartTest Maker**

**RN001. Usuários e Autenticação**

Existe um único tipo de usuário autenticado no sistema. O registro é feito com nome, e-mail e senha. O login é realizado via e-mail e senha. A autenticação é feita via JWT com expiração de 8 horas. O token JWT deve ser enviado no header [Authorization: Bearer <token>](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) para acessar rotas protegidas. Todas as rotas — exceto [/auth/login](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) e [/auth/register](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) — exigem token válido.

**RN002. Cadastro de Usuários**

Não é permitido cadastrar dois usuários com o mesmo e-mail. A senha deve ter no mínimo 6 caracteres. Nome, e-mail e senha são obrigatórios no registro. A senha é armazenada com hash bcrypt — nunca em texto puro.

**RN003. Projetos**

Apenas usuários autenticados podem criar, editar e remover projetos. Não é permitido criar dois projetos com o mesmo nome. Ao renomear um projeto, o nome é atualizado automaticamente em todos os artefatos vinculados: casos de teste, relatórios de sessão e condições de teste. Ao excluir um projeto, os artefatos vinculados não são excluídos automaticamente. Não é permitido editar ou remover projetos inexistentes.

**RN004. Geração de Artefatos**

Todo artefato gerado deve estar associado a um projeto existente. Os tipos de artefato disponíveis são: Caso de Teste, Relatório de Sessão e Condição de Teste. O ID de cada artefato é gerado automaticamente no formato PREFIXO-NNN (ex: TC-001, SR-001, CT-001). Não é permitido editar ou remover artefatos inexistentes.

**RN005. Casos de Teste**

Um caso de teste deve conter obrigatoriamente: título e ao menos um passo. Cada passo é composto por: ação e resultado esperado. Campos opcionais: prioridade, rastreabilidade, pré-condições, pós-condições. O caso de teste é gerado em português (PT) e traduzido automaticamente para inglês (EN) e espanhol (ES) via API MyMemory. Em caso de limite da API de tradução atingido, o texto original em PT é mantido. A prioridade padrão, quando não informada, é Média.

**RN006. Relatórios de Sessão**

Um relatório de sessão exige obrigatoriamente: testador, módulo testado e charter (objetivo da sessão). O relatório pode conter: notas (tipo I/B/R), bugs encontrados, perguntas e duração.

**RN007. Condições de Teste**

Uma condição de teste exige obrigatoriamente: requisitos testados e ao menos uma condição com descrição. Cada condição possui: ID sequencial, descrição e prioridade (Alta, Média ou Baixa).

**RN008. Exportação**

Todos os artefatos podem ser exportados nos formatos PDF, TXT e CSV. A exportação não requer conexão com o backend — é gerada localmente no navegador.

**RN009. Restrições e Validações**

Não é permitido acessar nenhuma rota protegida sem token JWT válido. Não é permitido criar projetos com nome duplicado. Não é permitido salvar casos de teste sem título e sem passos. Não é permitido salvar condições de teste sem requisitos e sem ao menos uma condição preenchida. Não é permitido salvar relatórios de sessão sem testador, módulo e charter.

**RN0010. Respostas HTTP**

O sistema retorna status HTTP apropriados para cada situação:
Status
Situação
201
Artefato criado com sucesso
200
Consulta ou atualização com sucesso
400
Campos obrigatórios ausentes ou inválidos
401
Token ausente, inválido ou expirado
404
Recurso não encontrado
409
Conflito — nome de projeto ou e-mail duplicado


**RN0011. Mensagens de Resposta**

O sistema retorna mensagens claras para cada situação, como:
	•	"Token não fornecido"
	•	"Token inválido ou expirado"
	•	"Já existe um projeto com esse nome"
	•	"E-mail já cadastrado"
	•	"A senha deve ter pelo menos 6 caracteres"
	•	["Missing required fields: title and steps"](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)