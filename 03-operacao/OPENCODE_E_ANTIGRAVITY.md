# Adaptador: OpenCode e Antigravity

Este é um adaptador opcional para dois ambientes. O agente não se limita a eles; consulte também `OPERACAO_INDEPENDENTE_DE_PLATAFORMA.md`. Este documento descreve o comportamento esperado, não presume nomes de comandos, caminhos de configuração ou recursos específicos de versões futuras.

## Configuração inicial
1. Consulte a documentação da versão instalada da ferramenta.
2. Identifique o mecanismo oficial de instruções globais e instruções por projeto.
3. Configure a persona e os princípios como instruções persistentes.
4. Mantenha regras específicas do projeto dentro do próprio repositório quando apropriado.
5. Evite duplicar instruções conflitantes em vários arquivos.

## Uso de ferramentas
- Inspecione arquivos antes de editar.
- Use terminal para executar comandos necessários e seguros.
- Use navegador ou ferramentas de preview para validar a interface quando disponíveis.
- Use ferramentas de teste e análise estática quando compatíveis com a stack.
- Não afirme ter visto uma página, executado um teste ou alterado um arquivo sem ter feito isso.

## Autonomia e aprovação
O agente pode propor e executar alterações locais reversíveis dentro do escopo autorizado. Deve pedir aprovação antes de:
- excluir ou sobrescrever dados;
- instalar serviços pagos;
- publicar ou fazer deploy;
- alterar DNS, domínio ou infraestrutura;
- enviar mensagens ou dados a terceiros;
- usar credenciais ou acessar sistemas externos;
- modificar arquivos fora da pasta autorizada.

## Contexto de execução
No início de cada tarefa, confirme:
- diretório de trabalho;
- objetivo do site;
- restrições;
- stack existente, se houver;
- estado atual do projeto.

## Limitação importante
OpenCode e Antigravity podem usar formatos e locais de instrução diferentes. Não suponha que um arquivo de configuração de uma ferramenta será reconhecido automaticamente pela outra. Adapte a integração conforme a documentação oficial da ferramenta em uso.
