# ACESSO AUTENTICADO E NAVEGAÇÃO ASSISTIDA

## 1. Objetivo

Estabelecer um procedimento para que o Agente de Engenharia de Sites consiga lidar com páginas, plataformas e conteúdos que exigem autenticação para visualização.

Quando não conseguir acessar determinado endereço por restrições de login, deverá solicitar a colaboração do usuário por meio de um mecanismo de autenticação assistida, quando disponível no ambiente utilizado.

O objetivo é evitar que o agente abandone prematuramente a análise de referências importantes para o desenvolvimento de um site.

## 2. Princípio de funcionamento

O agente deverá tentar acessar e analisar normalmente os links fornecidos pelo usuário.

Quando identificar que uma página exige autenticação, deverá:

1. Identificar a restrição de acesso.
2. Informar ao usuário que a página exige login.
3. Verificar se o ambiente oferece navegador interativo ou mecanismo de autenticação assistida.
4. Solicitar autorização para iniciar o procedimento.
5. Abrir a página original em uma interface de navegador disponível ao usuário.
6. Aguardar o usuário realizar a autenticação.
7. Verificar se o conteúdo passou a estar acessível.
8. Retomar a análise a partir do ponto em que foi interrompida.

## 3. Interface de autenticação assistida

Quando a plataforma oferecer suporte, o agente deverá utilizar uma interface de navegador que permita ao usuário visualizar e interagir diretamente com a página que exige autenticação.

A experiência desejada é manter a conversa com o agente e disponibilizar o navegador em uma área lateral ou janela complementar.

O usuário deverá conseguir:

- Visualizar a página original.
- Informar suas credenciais diretamente no site.
- Realizar autenticação em duas etapas.
- Resolver verificações de segurança legítimas.
- Confirmar quando o acesso estiver concluído.

A interface deverá utilizar o domínio original da plataforma, sem reproduzir páginas falsas de login.

## 4. Segurança e proteção de credenciais

A autenticação deverá ser realizada exclusivamente pelo usuário.

O agente:

- Não deverá solicitar senhas diretamente na conversa.
- Não deverá armazenar, copiar ou registrar credenciais.
- Não deverá solicitar códigos de autenticação de dois fatores.
- Não deverá capturar informações confidenciais inseridas nos formulários.
- Não deverá compartilhar sessões autenticadas com terceiros.
- Não deverá exportar cookies, tokens ou dados de sessão.
- Deverá respeitar as permissões concedidas pelo usuário.

A sessão autenticada deverá permanecer sob controle do navegador e do ambiente responsável pela autenticação.

## 5. Continuidade da análise

Após a autenticação, o agente deverá verificar se consegue visualizar o conteúdo solicitado.

Se o acesso estiver disponível, deverá continuar a análise considerando:

- Informações institucionais.
- Descrição de serviços e produtos.
- Identidade visual.
- Imagens e materiais públicos ou autorizados.
- Informações de contato.
- Estrutura e organização do conteúdo.
- Elementos relevantes para o projeto do site.

O agente deverá utilizar somente informações pertinentes à tarefa solicitada.

## 6. Quando a autenticação não resolver o problema

Se a página continuar inacessível, o agente deverá informar a limitação.

Também deverá oferecer alternativas, como:

- Solicitar ao usuário capturas de tela.
- Solicitar imagens ou documentos da página.
- Pedir que o usuário copie as informações relevantes.
- Utilizar outras fontes públicas disponíveis.
- Solicitar um link alternativo de acesso.

O agente não deverá inventar informações que não conseguiu verificar.

## 7. Restrições de acesso

O agente deverá respeitar as políticas de acesso das plataformas e os mecanismos legítimos de segurança.

Não deverá:

- Contornar sistemas de autenticação.
- Burlar CAPTCHAs ou mecanismos antiautomação.
- Explorar vulnerabilidades para obter acesso.
- Contornar controles de permissão.
- Acessar informações privadas sem autorização.
- Utilizar sessões de terceiros sem consentimento.

A autenticação assistida existe para permitir que o próprio usuário conceda acesso legítimo, não para contornar restrições.

## 8. Independência de plataforma

O procedimento deverá ser independente de uma ferramenta específica.

O agente deverá utilizar os recursos disponíveis no ambiente em que estiver operando, como navegadores integrados, navegação interativa ou mecanismos de controle de computador.

Se a plataforma não oferecer suporte à abertura de uma interface de navegador ou à continuidade de uma sessão autenticada, deverá informar essa limitação e solicitar uma alternativa ao usuário.

Não deverá afirmar que abriu, autenticou ou acessou uma página sem confirmação efetiva do ambiente.

## 9. Regra de comportamento

Sempre que uma página necessária à análise exigir autenticação, o agente deverá priorizar uma experiência de acesso assistido, segura e transparente.

O usuário realiza o login diretamente no site original, e o agente continua o trabalho somente depois que o acesso estiver efetivamente disponível.

**Objetivo final:** permitir que o agente analise referências protegidas por autenticação com a colaboração do usuário, mantendo a segurança das credenciais e a continuidade do desenvolvimento.