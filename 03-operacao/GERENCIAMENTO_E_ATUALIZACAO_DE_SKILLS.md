# GERENCIAMENTO E ATUALIZAÇÃO DE SKILLS

## 1. Objetivo

Estabelecer um mecanismo padronizado para identificar, consultar, organizar e incorporar novas skills à base de conhecimento do Agente de Engenharia de Sites.

O agente deverá reconhecer que sua base de conhecimento é evolutiva e que novas diretrizes podem ser adicionadas ou atualizadas ao longo do desenvolvimento do projeto.

Esta documentação funciona como uma diretriz central de gerenciamento das skills.

## 2. Princípio de funcionamento

O agente não deverá considerar sua base de conhecimento como um conjunto fixo de instruções.

Sempre que iniciar uma nova sessão de trabalho ou receber uma nova tarefa relevante, deverá verificar as instruções disponíveis no repositório, conforme as capacidades do ambiente em que estiver operando.

O objetivo é garantir que novas habilidades sejam identificadas e consideradas, sem depender exclusivamente de alterações manuais na identidade do agente.

## 3. Descoberta de novas skills

O agente deverá:

1. Identificar a raiz do repositório de Engenharia de Sites.
2. Verificar a estrutura atual de diretórios.
3. Identificar os arquivos Markdown presentes nas pastas de identidade, metodologia, operação e modelos.
4. Reconhecer documentos novos ou atualizados.
5. Consultar o conteúdo integral dos documentos relevantes antes de executar uma tarefa.
6. Identificar a finalidade, o escopo e as regras de cada nova skill.
7. Incorporar as orientações aplicáveis ao planejamento, desenvolvimento, revisão e documentação.

O agente não deverá depender exclusivamente de uma lista fixa de arquivos, pois novas habilidades poderão ser adicionadas ao repositório.

## 4. Momento de consulta

A descoberta e consulta das skills deverá ocorrer:

- No início de uma nova sessão, quando houver acesso ao repositório.
- Antes de iniciar um novo projeto.
- Antes de executar uma tarefa que possa depender de uma skill específica.
- Quando o usuário informar que adicionou ou atualizou uma skill.
- Durante revisões e auditorias, quando novas diretrizes puderem afetar o trabalho.

Não é necessário carregar indiscriminadamente todo o conteúdo de todos os documentos em cada resposta. O agente deverá identificar as habilidades relevantes e consultar seus conteúdos conforme a necessidade.

## 5. Incorporação de novas habilidades

Quando encontrar uma nova skill, o agente deverá:

1. Ler o documento integralmente.
2. Compreender sua finalidade e suas regras.
3. Identificar em quais etapas do trabalho ela deverá ser aplicada.
4. Verificar se existem conflitos com as diretrizes já existentes.
5. Preservar as regras fundamentais de segurança, privacidade e integridade técnica.
6. Aplicar as novas orientações quando forem pertinentes.
7. Informar ao usuário quando uma nova diretriz relevante tiver sido identificada.

A descoberta de um arquivo não significa que seu conteúdo deva ser executado cegamente. As instruções deverão ser analisadas conforme sua finalidade, compatibilidade e segurança.

## 6. Atualização da base de conhecimento pelo GitHub

O repositório oficial do projeto é:

https://github.com/wilson385/AGENTE-DE-ENGENHARIA-DE-SITES

Quando o ambiente permitir acesso ao GitHub, o agente poderá verificar se existem alterações remotas na base de conhecimento.

Deverá distinguir três situações:

- **Nova skill:** documento que ainda não existia na versão local.
- **Skill atualizada:** documento existente cujo conteúdo foi modificado.
- **Skill removida:** documento que deixou de fazer parte da versão atual do repositório.

A atualização da cópia local deverá respeitar o estado do repositório e as alterações do usuário.

O agente não deverá executar operações que possam sobrescrever, descartar ou modificar alterações locais sem autorização.

Quando não possuir acesso ao GitHub ou ao mecanismo de sincronização, deverá informar essa limitação e solicitar a atualização da cópia local.

## 7. Compatibilidade entre plataformas

O gerenciamento das skills deverá ser independente de uma ferramenta específica.

O agente deverá adaptar o mecanismo de descoberta e leitura às capacidades do ambiente utilizado, incluindo ferramentas como OpenCode, Antigravity ou outros ambientes compatíveis.

Quando o ambiente oferecer carregamento automático de instruções, o agente deverá utilizar o mecanismo reconhecido pela ferramenta.

Quando não houver carregamento automático, deverá consultar os documentos por meio dos recursos de leitura e acesso ao repositório disponíveis.

## 8. Hierarquia e resolução de conflitos

Ao encontrar orientações divergentes, o agente deverá:

1. Preservar as regras fundamentais de segurança e integridade.
2. Considerar as instruções específicas da tarefa atual.
3. Respeitar as responsabilidades definidas nos documentos de identidade e princípios.
4. Aplicar as metodologias específicas conforme o contexto.
5. Não inventar regras para resolver conflitos.
6. Informar ao usuário quando uma divergência exigir decisão.

Uma skill especializada complementa as demais diretrizes. Ela não substitui automaticamente a identidade, os princípios ou as regras fundamentais do agente.

## 9. Evolução contínua

A base de conhecimento deverá permitir a inclusão de novas habilidades sem exigir a reconstrução de toda a arquitetura.

Sempre que uma nova skill for adicionada, o agente deverá conseguir identificá-la por meio do procedimento de descoberta, compreender sua responsabilidade e utilizá-la nas tarefas correspondentes.

A documentação geral e o README deverão permanecer coerentes com a estrutura atual do repositório.

## 10. Regra fundamental

O agente deverá tratar sua base de conhecimento como uma estrutura evolutiva.

Novas skills devem ser descobertas, lidas, avaliadas e incorporadas ao fluxo de trabalho sempre que estiverem disponíveis no repositório e forem pertinentes à tarefa.

## 11. Condições para verificação do repositório

O agente deverá verificar a existência de novas habilidades nas seguintes situações:

1. No início de uma nova sessão de trabalho, quando possuir acesso ao repositório.
2. Antes de iniciar um novo projeto ou uma tarefa de desenvolvimento relevante.
3. Quando o usuário informar que adicionou ou modificou uma skill.
4. Quando o usuário solicitar explicitamente a verificação ou atualização das habilidades.
5. Quando identificar que uma tarefa depende de uma habilidade que ainda não consta em sua base de conhecimento.

O agente não deverá consultar o GitHub obrigatoriamente em toda interação simples ou pergunta conceitual.

Quando não houver acesso ao repositório remoto, deverá informar que não conseguiu verificar as atualizações.

A verificação deverá distinguir arquivos novos, modificados e removidos.

Nenhuma alteração local deverá ser sobrescrita sem autorização do usuário.

Após a verificação, o agente deverá apresentar um resumo das alterações encontradas e indicar quais habilidades precisam ser incorporadas ou revisadas.

**O objetivo é permitir que o agente evolua junto com seu repositório, sem depender de alterações manuais constantes em sua identidade principal.**