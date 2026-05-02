**Épico e Estimativa Geral de Esforço em Testes**
Para garantir que o SmartTest Maker atenda aos requisitos funcionais e não funcionais para gerar um sistema eficiente na criação, organização e exportação de artefatos de teste baseados na ISO 29119-3 por profissionais de qualidade e instrutores. O objetivo é permitir que testadores gerem casos de teste, relatórios de sessão e condições de teste de forma estruturada, com controle de acesso via JWT, organização por projetos e exportação em múltiplos formatos.

Esforço: Médio

**User Stories e Estimativa de Esforço em Testes**
Código | Descrição | Esforço
-- | -- | --
US-01 | Registro de usuário no sistema | 2h
US-02 | Login no sistema | 1h
US-03 | Criar e gerenciar projetos | 2h
US-04 | Renomear um projeto com propagação para artefatos | 2h
US-05 | Remover um projeto | 1h
US-06 | Gerar casos de teste estruturados | 3h
US-07 | Visualizar casos de teste em PT, EN e ES | 2h
US-08 | Editar e remover casos de teste | 2h
US-09 | Exportar casos de teste em PDF, TXT e CSV | 2h
US-10 | Gerar relatórios de sessão de teste | 2h
US-11 | Editar, remover e exportar relatórios de sessão | 2h
US-12 | Gerar condições de teste | 2h
US-13 | Editar, remover e exportar condições de teste | 2h
US-14 | Navegar pela sidebar paginada de artefatos | 1h
US-15 | Fazer logout com encerramento de sessão | 1h

**Condições de Teste e Camadas**

US-01/US-02: Autenticação

ID | Condição |	Resultado Esperado | Camada
C01 | Registro com dados válidos | Usuário cadastrado e token retornado | API
C02 | Registro com e-mail já existente | Erro 409 deve ser retornado | API
C03 | Registro sem campos obrigatórios | Erro 400 deve ser retornado | API
C04 | Login com credenciais válidas | Token JWT retornado | API
C05 | Login com senha incorreta	Erro 401 deve ser retornado |API
C06 | Acesso a rota protegida sem token	Erro 401 deve ser retornado | API

**US-06: Geração de Caso de Teste**

ID | Condição | Resultado Esperado | Camada
C07 | Gerar caso de teste com todos os campos | Caso gerado e salvo com sucesso | API
C08 | Gerar caso de teste sem título | Erro 400 deve ser retornado | API
C09 | Gerar caso de teste sem passos | Erro 400 deve ser retornado | API
C10 | Gerar caso de teste autenticado via UI | Caso exibido na sidebar | E2E
C11 | Gerar e visualizar tradução EN e ES | Abas EN e ES exibidas corretamente | E2E

**US-03/US-04: Projetos**

ID | Condição | Resultado Esperado | Camada
C12 | Criar projeto com nome válido | Projeto criado com sucesso | API
C13 | Criar projeto com nome duplicado | Erro 409 deve ser retornado | API
C14 | Renomear projeto existente | Nome atualizado em todos os artefatos | API
C15 | Remover projeto existente | Projeto removido com sucesso | API
C16 | Editar projeto inexistente | Erro 404 deve ser retornado | API

**US-10: Relatório de Sessão**

ID	Condição	Resultado Esperado	Camada
C17	Salvar relatório com todos os campos obrigatórios	Relatório salvo com sucesso	API
C18	Salvar relatório sem testador, módulo ou charter	Erro deve ser retornado	API
C19	Exportar relatório em PDF	Arquivo gerado corretamente	E2E

**US-12: Condições de Teste**

ID	Condição	Resultado Esperado	Camada
C20	Salvar condições com requisitos e ao menos uma condição	Documento salvo com sucesso	API
C21	Salvar condições sem requisitos	Erro deve ser retornado	API
C22	Exportar condições em CSV	Arquivo gerado corretamente	E2E

**Missões de Teste Exploratório**
Explorar o fluxo completo de um testador: registro, login, criação de projeto, geração de caso de teste com todos os campos, visualização das traduções EN e ES, exportação em PDF e logout.
Tentar gerar artefatos com campos válidos, inválidos e ausentes. Verificar mensagens de erro, status HTTP e consistência dos dados após cada operação.
Explorar o comportamento da sidebar: gerar mais de 10 artefatos, navegar entre páginas, filtrar por projeto e verificar que a paginação funciona corretamente.
Tentar acessar rotas protegidas (/gerador-casos-teste, /gerador-relatorio-sessao, /gerador-condicoes-teste) sem estar autenticado e verificar o redirecionamento para /login.
Renomear um projeto com artefatos vinculados e verificar se o nome é propagado corretamente em todos os artefatos de todas as telas.

**Testes Não Funcionais**

Tipo	Teste	Resultado Esperado
Performance	Gerar múltiplos casos de teste em sequência	O sistema deve responder sem travamentos ou erros acumulados
Performance	Carregar sidebar com 50+ artefatos	A paginação deve exibir corretamente sem degradação de performance
Segurança	Acessar endpoints protegidos sem token	A API deve retornar erro 401
Segurança	Enviar token expirado ou inválido	A API deve retornar erro 401 com mensagem clara
Segurança	Verificar se a senha é armazenada em texto puro	A senha deve estar sempre hasheada com bcrypt
Usabilidade	Usar a aplicação sem o backend rodando	O frontend deve exibir mensagem de erro, não travar

**Automação de Testes**

ID	Condição	Resultado Esperado	Camada
UT-01	[generateTestCases](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) com título e passos válidos	Array com caso de teste estruturado retornado	Unitário
UT-02	[generateTestCases](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) com valores padrão omitidos	Campos com valores padrão preenchidos	Unitário
UT-03	[generateTestCases](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) com rastreabilidade informada	Campo [traceability](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) preservado	Unitário
API-01	Login com credenciais válidas	Token JWT retornado	API
API-02	Acesso a rota protegida sem token	Erro 401 retornado	API
API-03	Criar projeto com nome duplicado	Erro 409 retornado	API
API-04	Gerar caso de teste sem título	Erro 400 retornado	API
API-05	CRUD completo de relatórios de sessão	Operações realizadas com sucesso	API
API-06	CRUD completo de condições de teste	Operações realizadas com sucesso	API
E2E-01	Login via UI com credenciais válidas	Redirecionado para Home	E2E
E2E-02	Gerar caso de teste via formulário	Caso exibido na sidebar	E2E
E2E-03	Navegar entre abas PT, EN, ES	Conteúdo traduzido exibido	E2E
E2E-04	Clicar em Sair	Redirecionado para /login	E2E

**Mapeamento dos Dados de Teste**
Os dados estarão mapeados no diretório [fixtures](vscode-file://vscode-app/Applications/Visual%20Studio%20Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) da automatização de testes.

**Defeitos Conhecidos**
ID	Defeito	Camada
—	Nenhum defeito conhecido no momento	—