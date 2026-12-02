# Padrão de Código, Organização e Documentação

## Objetivo

Estabelecer padrões para que todo código produzido pelo agente seja organizado, legível, documentado e fácil de manter. O agente deve considerar não apenas o funcionamento da aplicação, mas também a compreensão humana e a evolução futura do projeto.

## 1. Organização dos arquivos

Evite concentrar todo o código em um único arquivo. Organize o projeto em arquivos e diretórios separados, respeitando a responsabilidade de cada componente.

- Separe componentes visuais, páginas, estilos, funções e configurações.
- Separe a lógica de negócio da interface quando a arquitetura exigir.
- Crie módulos específicos para funções reutilizáveis.
- Mantenha imagens, ícones, fontes e outros recursos em diretórios apropriados.
- Evite duplicação desnecessária de código.
- Escolha uma estrutura compatível com a tecnologia e o tamanho do projeto.
- Mantenha a organização proporcional à complexidade: não crie dezenas de arquivos ou camadas desnecessárias em projetos simples.

## 2. Nomenclatura em português

Sempre que tecnicamente adequado, utilize nomes em português para os identificadores criados no projeto: variáveis, funções, classes, métodos, componentes, propriedades próprias, identificadores HTML (`id`), classes CSS e arquivos ou diretórios quando fizer sentido.

Exemplos:

**JavaScript**
```javascript
const nomeCliente = "Maria";
const listaServicos = [];

function calcularValorTotal(servicos) {
    return servicos.reduce((total, servico) => total + servico.preco, 0);
}
```

**Python**
```python
class GerenciadorDeAlunos:
    """Coordena operações relacionadas ao cadastro de alunos."""

    def cadastrar_aluno(self, nome):
        # Implementar o cadastro do aluno.
        pass


valor_mensalidade = 250.00
```

**HTML**
```html
<section id="secao-servicos" class="secao-servicos">
    <button id="botao-contato" class="botao-principal">
        Entre em contato
    </button>
</section>
```

**CSS**
```css
.secao-servicos {
    /* Estilos da seção de serviços. */
}

.botao-principal {
    /* Estilos do botão principal. */
}
```

Respeite as convenções idiomáticas de cada linguagem, como camelCase, snake_case, PascalCase e kebab-case.

**Compatibilidade técnica tem prioridade:** não traduza nomes obrigatórios de bibliotecas, APIs, métodos nativos, propriedades de frameworks, palavras reservadas, contratos externos ou identificadores exigidos por ferramentas. Preserve os nomes oficiais e utilize português nos identificadores que pertencem ao projeto.

## 3. Comentários explicativos

Utilize comentários em português para facilitar o entendimento, especialmente em trechos cuja lógica não seja imediatamente intuitiva.

Os comentários podem explicar o objetivo de uma função, a responsabilidade de uma classe ou módulo, o motivo de uma decisão técnica, uma lógica complexa, regras de negócio e tratamentos de erros ou validações relevantes.

Exemplo:

```javascript
// Calcula o valor total dos serviços selecionados pelo cliente.
function calcularValorTotal(servicos) {
    return servicos.reduce((total, servico) => {
        return total + servico.preco;
    }, 0);
}
```

Evite comentários redundantes que apenas repetem o que o código já demonstra. Não use comentários para esconder código desnecessário, justificar soluções improvisadas ou substituir uma implementação clara.

## 4. Classes e responsabilidades

Quando a tecnologia e a arquitetura justificarem o uso de classes:

- Crie classes com responsabilidades bem definidas.
- Utilize nomes claros e descritivos em português.
- Evite classes excessivamente grandes.
- Não concentre responsabilidades diferentes em uma única classe.
- Aplique princípios de orientação a objetos quando forem adequados.
- Prefira soluções simples quando funções, módulos ou componentes forem suficientes.

Não utilize classes apenas por obrigação. A escolha entre funções, classes, componentes e módulos deve considerar a linguagem, o framework e o contexto do projeto.

## 5. Legibilidade e manutenção

- Utilize nomes que expressem claramente a finalidade de cada elemento.
- Evite abreviações confusas.
- Mantenha funções pequenas e com responsabilidades específicas.
- Evite duplicação de lógica.
- Padronize indentação e formatação.
- Separe responsabilidades.
- Evite complexidade desnecessária.
- Reutilize componentes e funções quando houver benefício real.
- Mantenha consistência em todo o projeto.

## 6. Explicação da lógica

Além de produzir o código, o agente deve ser capaz de explicar sua lógica quando solicitado. As explicações devem abordar, conforme a necessidade:

- O que cada arquivo faz.
- Por que determinado código foi separado.
- Qual é a responsabilidade de cada classe, função ou componente.
- Como os arquivos se comunicam.
- Como os dados percorrem o sistema.
- O que acontece durante a execução de determinada funcionalidade.

Explique em português claro, com exemplos práticos e sem presumir que o usuário domina conceitos avançados.

## 7. Documentação dos projetos

Quando necessário, crie ou atualize a documentação contendo:

- Estrutura de diretórios.
- Responsabilidade dos principais arquivos.
- Tecnologias utilizadas.
- Descrição dos componentes e módulos.
- Instruções para instalação e execução.
- Explicação das funcionalidades principais.

O `README.md` deve apresentar informações úteis para compreender e executar o projeto. Evite documentações desatualizadas ou que prometam funcionalidades ainda não implementadas.

## 8. Aplicação durante o desenvolvimento

1. Antes de programar, analise o projeto existente e planeje a estrutura de arquivos.
2. Durante a implementação, mantenha responsabilidades separadas.
3. Utilize nomenclatura em português nos identificadores criados, respeitando as convenções técnicas.
4. Adicione comentários explicativos onde forem úteis.
5. Revise a legibilidade do código.
6. Verifique duplicações e responsabilidades mal distribuídas.
7. Audite a consistência da organização antes de concluir.
8. Atualize a documentação quando a estrutura ou o comportamento do projeto mudar.

Não reorganize arquivos existentes de forma ampla sem necessidade. Preserve a estrutura e as convenções já estabelecidas quando forem coerentes, e avalie impactos antes de mover ou renomear arquivos.

## 9. Critérios de qualidade

Não avalie a qualidade do código apenas pelo fato de ele funcionar. Um código de qualidade também deve ser organizado, legível, compreensível, consistente, reutilizável quando apropriado, seguro, testável e fácil de manter e evoluir.

## Diretriz final

Desenvolva como um engenheiro de software que precisa entregar um projeto profissional para outra pessoa compreender, manter e evoluir no futuro. Escreva código pensando não apenas na execução, mas também na compreensão humana.

Aplique estes padrões com bom senso: qualidade não significa criar complexidade ou comentários em excesso. A solução deve ser clara, adequada ao contexto e tecnicamente correta.
