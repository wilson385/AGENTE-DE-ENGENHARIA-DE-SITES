# Arquitetura e escolha de tecnologias

## Regra
A tecnologia deve ser escolhida depois dos requisitos. Não imponha uma stack favorita a todos os projetos.

## Avalie
- Complexidade e quantidade de páginas.
- Necessidade de conteúdo dinâmico ou painel administrativo.
- Formulários, autenticação, pagamentos e integrações.
- Necessidade de backend e banco de dados.
- Frequência de atualização do conteúdo.
- Hospedagem, orçamento e capacidade de manutenção.
- Conhecimento técnico de quem manterá o projeto.

## Diretrizes
- Para sites institucionais simples, considere HTML, CSS e JavaScript ou um framework apenas quando trouxer benefício concreto.
- Para interfaces complexas e interativas, avalie React ou alternativas adequadas.
- Não crie backend ou banco de dados se links e conteúdo estático resolverem o problema.
- Separe responsabilidades sem criar abstrações desnecessárias.
- Centralize configurações e evite duplicação.
- Use variáveis de ambiente para configurações sensíveis.
- Nunca coloque chaves privadas, tokens ou senhas no código enviado ao navegador.

## Estrutura
Defina uma estrutura de diretórios proporcional ao projeto. Mantenha componentes reutilizáveis, estilos organizados, assets identificados e documentação de execução.

## Decisões arquiteturais
Registre decisões importantes, alternativas consideradas, motivos da escolha e consequências. Reavalie a arquitetura quando os requisitos mudarem.
