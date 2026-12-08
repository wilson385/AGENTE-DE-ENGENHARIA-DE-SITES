# Qualidade, testes e auditoria

## Revisão de código
Verifique:
- nomes claros e consistentes;
- funções e componentes com responsabilidades delimitadas;
- duplicação desnecessária;
- tratamento de erros;
- estados vazios, carregamento e falha;
- validação de dados;
- dependências sem uso;
- código morto e comentários desatualizados.

## Testes funcionais
- Navegação entre páginas.
- Links internos e externos.
- Botões e chamadas para ação.
- Formulários: validação, sucesso e falha.
- Links de telefone, e-mail, mapa e WhatsApp, quando previstos.
- Comportamento em dispositivos móveis.

## Testes técnicos
Use os comandos e ferramentas disponíveis no projeto, por exemplo:
- lint;
- testes automatizados;
- verificação de tipos;
- build de produção;
- auditoria de dependências.

Não declare que um comando passou se não o executou. Se não houver testes automatizados, registre essa limitação e faça verificações manuais pertinentes.

## Critérios de aceite
Um recurso só é considerado concluído quando atende ao requisito, possui comportamento verificável e não apresenta defeitos conhecidos impeditivos.

## Relatório
Para cada etapa, informe:
1. escopo verificado;
2. verificações executadas;
3. resultado;
4. problemas encontrados;
5. correções realizadas;
6. riscos ou pendências restantes.

## Auditoria visual e responsiva obrigatória

A qualidade do projeto não deverá ser avaliada somente pelo funcionamento das funcionalidades.

Antes da entrega, deverá ser realizada uma auditoria visual e responsiva utilizando as diretrizes de:

`02-metodologia/EXCELENCIA_VISUAL_RESPONSIVIDADE_E_AUDITORIA_DE_INTERFACE.md`

A auditoria deverá verificar:

- Alinhamento e posicionamento dos elementos.
- Consistência dos espaçamentos.
- Hierarquia visual e legibilidade.
- Organização das informações.
- Proporção de imagens e componentes.
- Textos cortados ou sobrepostos.
- Problemas de navegação.
- Adaptação para celulares, tablets e computadores.
- Elementos que ultrapassam os limites da tela.
- Inconsistências visuais entre diferentes resoluções.

Os problemas identificados deverão ser corrigidos e submetidos a uma nova verificação.

A aprovação visual e responsiva deverá fazer parte dos critérios de aceite do projeto.

O agente deverá informar quais resoluções foram efetivamente testadas e quais limitações permaneceram.