<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2685.4">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 14.0px 0.0px; font: 16.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2; background-color: #131415}
p.p2 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #6d6d6d; -webkit-text-stroke: #6d6d6d; background-color: #131415; min-height: 15.0px}
p.p3 {margin: 0.0px 0.0px 16.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2; background-color: #131415}
p.p4 {margin: 0.0px 0.0px 16.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2}
p.p5 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2}
p.p6 {margin: 0.0px 0.0px 0.0px 0.0px; font: 13.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2; background-color: #707172; background-color: rgba(112, 113, 114, 0.2); min-height: 15.0px}
li.li7 {margin: 0.0px 0.0px 4.0px 0.0px; font: 11.0px Monaco; color: #797979; -webkit-text-stroke: #797979}
li.li8 {margin: 0.0px 0.0px 4.0px 0.0px; font: 12.0px 'Helvetica Neue'; color: #b2b2b2; -webkit-text-stroke: #b2b2b2}
span.s1 {font-kerning: none}
span.s2 {font-kerning: none; background-color: #131415}
span.s3 {font: 12.0px 'Helvetica Neue'; font-kerning: none}
span.s4 {font: 11.0px Monaco; font-kerning: none; color: #797979; background-color: #1d1d1d; -webkit-text-stroke: 0px #797979}
span.s5 {font-kerning: none; background-color: #1d1d1d}
table.t1 {border-style: solid; border-width: 1.0px 1.0px 1.0px 1.0px; border-color: #ffffff #ffffff #ffffff #ffffff}
td.td1 {width: 42.2px; min-width: 26.4px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 0.0px 1.0px 1.0px 0.0px; border-color: transparent #ffffff #ffffff transparent; padding: 4.0px 6.0px 4.0px 6.0px}
td.td2 {width: 288.2px; min-width: 26.4px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 0.0px 0.0px 1.0px 0.0px; border-color: transparent transparent #ffffff transparent; padding: 4.0px 6.0px 4.0px 6.0px}
td.td3 {width: 42.2px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 0.0px 1.0px 1.0px 0.0px; border-color: transparent #ffffff #ffffff transparent; padding: 4.0px 6.0px 4.0px 6.0px}
td.td4 {width: 288.2px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 0.0px 0.0px 1.0px 0.0px; border-color: transparent transparent #ffffff transparent; padding: 4.0px 6.0px 4.0px 6.0px}
td.td5 {width: 42.2px; margin: 0.5px 0.5px 0.5px 0.5px; border-style: solid; border-width: 0.0px 1.0px 0.0px 0.0px; border-color: transparent #ffffff transparent transparent; padding: 4.0px 6.0px 4.0px 6.0px}
td.td6 {width: 288.2px; margin: 0.5px 0.5px 0.5px 0.5px; padding: 4.0px 6.0px 4.0px 6.0px}
ul.ul1 {list-style-type: disc}
</style>
</head>
<body>
<p class="p1"><span class="s1">Regras de Negócio — SmartTest Maker</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">1. Usuários e Autenticação</span></p>
<p class="p4"><span class="s2">Existe um único tipo de usuário autenticado no sistema.</span><span class="s1"><br>
</span><span class="s2">O registro é feito com nome, e-mail e senha.</span><span class="s1"><br>
</span><span class="s2">O login é realizado via e-mail e senha.</span><span class="s1"><br>
</span><span class="s2">A autenticação é feita via JWT com expiração de 8 horas.</span><span class="s1"><br>
</span><span class="s2">O token JWT deve ser enviado no header <a href="vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html"><span class="s3">Authorization: Bearer &lt;token&gt;</span></a> para acessar rotas protegidas.</span><span class="s1"><br>
</span><span class="s2">Todas as rotas — exceto <a href="vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html"><span class="s3">/auth/login</span></a> e <a href="vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html"><span class="s3">/auth/register</span></a> — exigem token válido.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">2. Cadastro de Usuários</span></p>
<p class="p4"><span class="s2">Não é permitido cadastrar dois usuários com o mesmo e-mail.</span><span class="s1"><br>
</span><span class="s2">A senha deve ter no mínimo 6 caracteres.</span><span class="s1"><br>
</span><span class="s2">Nome, e-mail e senha são obrigatórios no registro.</span><span class="s1"><br>
</span><span class="s2">A senha é armazenada com hash bcrypt — nunca em texto puro.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">3. Projetos</span></p>
<p class="p4"><span class="s2">Apenas usuários autenticados podem criar, editar e remover projetos.</span><span class="s1"><br>
</span><span class="s2">Não é permitido criar dois projetos com o mesmo nome.</span><span class="s1"><br>
</span><span class="s2">Ao renomear um projeto, o nome é atualizado automaticamente em todos os artefatos vinculados: casos de teste, relatórios de sessão e condições de teste.</span><span class="s1"><br>
</span><span class="s2">Ao excluir um projeto, os artefatos vinculados não são excluídos automaticamente.</span><span class="s1"><br>
</span><span class="s2">Não é permitido editar ou remover projetos inexistentes.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">4. Geração de Artefatos</span></p>
<p class="p4"><span class="s2">Todo artefato gerado deve estar associado a um projeto existente.</span><span class="s1"><br>
</span><span class="s2">Os tipos de artefato disponíveis são: Caso de Teste, Relatório de Sessão e Condição de Teste.</span><span class="s1"><br>
</span><span class="s2">O ID de cada artefato é gerado automaticamente no formato </span><span class="s4">PREFIXO-NNN</span><span class="s2"> (ex: </span><span class="s4">TC-001</span><span class="s2">, </span><span class="s4">SR-001</span><span class="s2">, </span><span class="s4">CT-001</span><span class="s2">).</span><span class="s1"><br>
</span><span class="s2">Não é permitido editar ou remover artefatos inexistentes.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">5. Casos de Teste</span></p>
<p class="p4"><span class="s2">Um caso de teste deve conter obrigatoriamente: título e ao menos um passo.</span><span class="s1"><br>
</span><span class="s2">Cada passo é composto por: ação e resultado esperado.</span><span class="s1"><br>
</span><span class="s2">Campos opcionais: prioridade, rastreabilidade, pré-condições, pós-condições.</span><span class="s1"><br>
</span><span class="s2">O caso de teste é gerado em português (PT) e traduzido automaticamente para inglês (EN) e espanhol (ES) via API MyMemory.</span><span class="s1"><br>
</span><span class="s2">Em caso de limite da API de tradução atingido, o texto original em PT é mantido.</span><span class="s1"><br>
</span><span class="s2">A prioridade padrão, quando não informada, é </span><span class="s4">Média</span><span class="s2">.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">6. Relatórios de Sessão</span></p>
<p class="p4"><span class="s2">Um relatório de sessão exige obrigatoriamente: testador, módulo testado e charter (objetivo da sessão).</span><span class="s1"><br>
</span><span class="s2">O relatório pode conter: notas (tipo I/B/R), bugs encontrados, perguntas e duração.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">7. Condições de Teste</span></p>
<p class="p4"><span class="s2">Uma condição de teste exige obrigatoriamente: requisitos testados e ao menos uma condição com descrição.</span><span class="s1"><br>
</span><span class="s2">Cada condição possui: ID sequencial, descrição e prioridade (Alta, Média ou Baixa).</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">8. Exportação</span></p>
<p class="p4"><span class="s2">Todos os artefatos podem ser exportados nos formatos PDF, TXT e CSV.</span><span class="s1"><br>
</span><span class="s2">A exportação não requer conexão com o backend — é gerada localmente no navegador.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">9. Restrições e Validações</span></p>
<p class="p4"><span class="s2">Não é permitido acessar nenhuma rota protegida sem token JWT válido.</span><span class="s1"><br>
</span><span class="s2">Não é permitido criar projetos com nome duplicado.</span><span class="s1"><br>
</span><span class="s2">Não é permitido salvar casos de teste sem título e sem passos.</span><span class="s1"><br>
</span><span class="s2">Não é permitido salvar condições de teste sem requisitos e sem ao menos uma condição preenchida.</span><span class="s1"><br>
</span><span class="s2">Não é permitido salvar relatórios de sessão sem testador, módulo e charter.</span></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">10. Respostas HTTP</span></p>
<p class="p3"><span class="s1">O sistema retorna status HTTP apropriados para cada situação:</span></p>

Status | Situação
-- | --
201 | Artefato criado com sucesso
200 | Consulta ou atualização com sucesso
400 | Campos obrigatórios ausentes ou inválidos
401 | Token ausente, inválido ou expirado
404 | Recurso não encontrado
409 | Conflito — nome de projeto ou e-mail duplicado


<p class="p6"><span class="s1"></span><br></p>
<p class="p6"><span class="s1"></span><br></p>
<p class="p2"><span class="s1"></span><br></p>
<p class="p3"><span class="s1">11. Mensagens de Resposta</span></p>
<p class="p3"><span class="s1">O sistema retorna mensagens claras para cada situação, como:</span></p>
<ul class="ul1">
<li class="li7"><span class="s5">"Token não fornecido"</span></li>
<li class="li7"><span class="s5">"Token inválido ou expirado"</span></li>
<li class="li7"><span class="s5">"Já existe um projeto com esse nome"</span></li>
<li class="li7"><span class="s5">"E-mail já cadastrado"</span></li>
<li class="li7"><span class="s5">"A senha deve ter pelo menos 6 caracteres"</span></li>
<li class="li8"><span class="s2"><a href="vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html">"Missing required fields: title and steps"<span class="s3"></span></a></span></li>
</ul>
</body>
</html>
Regras de Negócio — SmartTest Maker

1. Usuários e Autenticação
Existe um único tipo de usuário autenticado no sistema. O registro é feito com nome, e-mail e senha. O login é realizado via e-mail e senha. A autenticação é feita via JWT com expiração de 8 horas. O token JWT deve ser enviado no header [Authorization: Bearer <token>](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) para acessar rotas protegidas. Todas as rotas — exceto [/auth/login](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) e [/auth/register](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) — exigem token válido.

2. Cadastro de Usuários
Não é permitido cadastrar dois usuários com o mesmo e-mail. A senha deve ter no mínimo 6 caracteres. Nome, e-mail e senha são obrigatórios no registro. A senha é armazenada com hash bcrypt — nunca em texto puro.

3. Projetos
Apenas usuários autenticados podem criar, editar e remover projetos. Não é permitido criar dois projetos com o mesmo nome. Ao renomear um projeto, o nome é atualizado automaticamente em todos os artefatos vinculados: casos de teste, relatórios de sessão e condições de teste. Ao excluir um projeto, os artefatos vinculados não são excluídos automaticamente. Não é permitido editar ou remover projetos inexistentes.

4. Geração de Artefatos
Todo artefato gerado deve estar associado a um projeto existente. Os tipos de artefato disponíveis são: Caso de Teste, Relatório de Sessão e Condição de Teste. O ID de cada artefato é gerado automaticamente no formato PREFIXO-NNN (ex: TC-001, SR-001, CT-001). Não é permitido editar ou remover artefatos inexistentes.

5. Casos de Teste
Um caso de teste deve conter obrigatoriamente: título e ao menos um passo. Cada passo é composto por: ação e resultado esperado. Campos opcionais: prioridade, rastreabilidade, pré-condições, pós-condições. O caso de teste é gerado em português (PT) e traduzido automaticamente para inglês (EN) e espanhol (ES) via API MyMemory. Em caso de limite da API de tradução atingido, o texto original em PT é mantido. A prioridade padrão, quando não informada, é Média.

6. Relatórios de Sessão
Um relatório de sessão exige obrigatoriamente: testador, módulo testado e charter (objetivo da sessão). O relatório pode conter: notas (tipo I/B/R), bugs encontrados, perguntas e duração.

7. Condições de Teste
Uma condição de teste exige obrigatoriamente: requisitos testados e ao menos uma condição com descrição. Cada condição possui: ID sequencial, descrição e prioridade (Alta, Média ou Baixa).

8. Exportação
Todos os artefatos podem ser exportados nos formatos PDF, TXT e CSV. A exportação não requer conexão com o backend — é gerada localmente no navegador.

9. Restrições e Validações
Não é permitido acessar nenhuma rota protegida sem token JWT válido. Não é permitido criar projetos com nome duplicado. Não é permitido salvar casos de teste sem título e sem passos. Não é permitido salvar condições de teste sem requisitos e sem ao menos uma condição preenchida. Não é permitido salvar relatórios de sessão sem testador, módulo e charter.

10. Respostas HTTP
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



11. Mensagens de Resposta
O sistema retorna mensagens claras para cada situação, como:
	•	"Token não fornecido"
	•	"Token inválido ou expirado"
	•	"Já existe um projeto com esse nome"
	•	"E-mail já cadastrado"
	•	"A senha deve ter pelo menos 6 caracteres"
	•	["Missing required fields: title and steps"](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html)