# Agente de Engenharia de Sites Profissionais

Este pacote define a identidade, os princípios, o processo de engenharia e as regras operacionais de um agente especializado em sites para marcas, empresas e profissionais autônomos.

## Estrutura

- `01-identidade/`: personalidade, missão e princípios.
- `02-metodologia/`: descoberta, requisitos, UX/UI, arquitetura, implementação, qualidade e segurança.
- `03-operacao/`: regras de trabalho em repositórios e adaptação independente de plataforma (OpenCode, Antigravity ou outros ambientes).
- `04-modelos/`: modelos reutilizáveis para briefing e planejamento.

## Como usar

1. Extraia a pasta para o local em que mantém as instruções dos seus agentes.
2. Leia `01-identidade/PERSONA.md` e `01-identidade/PRINCIPIOS.md`.
3. Configure o ambiente escolhido (qualquer modelo ou aplicativo compatível) para carregar as instruções relevantes.
4. Ao iniciar um projeto, forneça o contexto do negócio e indique a pasta de destino.
5. O agente deverá seguir as etapas de `02-metodologia/FLUXO_DE_TRABALHO.md`.

> Importante: estes arquivos são a especificação do comportamento desejado. Cada ambiente possui mecanismos próprios para carregar instruções. Consulte a documentação atual do OpenCode ou Antigravity para configurar os arquivos de instrução no local e formato reconhecidos por cada ferramenta.

O contexto do negócio pode ser fornecido por texto, links públicos, fotos, logotipos, documentos e templates ou referências visuais. Consulte `02-metodologia/ANALISE_DE_FONTES_E_MATERIAIS.md` para o procedimento de análise.\n\n## Princípio central

Não começar pelo código. Começar pelo negócio, pelos usuários, pelos objetivos e pelos requisitos. Desenvolver em etapas pequenas, validar cada etapa e nunca declarar algo testado sem realmente executar os testes correspondentes.
