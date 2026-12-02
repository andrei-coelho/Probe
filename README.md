
<img src="./probe.gif" style="width: 100%;"/>             
                        
# PROBE

## Visão do Projeto e Diretrizes de Desenvolvimento

**Versão 3.0 — Dezembro de 2026**

---

# 1. Visão geral

O Probe é um ambiente de desenvolvimento e experimentação do comportamento de modelos de linguagem (LLMs).

Seu objetivo é oferecer ao desenvolvedor um ambiente controlado para construir prompts, organizar contextos, executar experimentos, avaliar respostas e comparar o comportamento de diferentes modelos.

O Probe não pretende impor uma metodologia de desenvolvimento ou uma definição universal de qualidade. Ele fornece ferramentas para que o desenvolvedor conduza suas próprias experimentações.

A ferramenta é organizada em torno de um console interativo, apoiado por uma Engine responsável pela execução, avaliação, persistência e gerenciamento dos experimentos.

O desenvolvedor define o que deseja testar, quais contextos são relevantes e quais critérios determinam um resultado satisfatório.

O Probe oferece as operações necessárias para realizar esse processo de maneira organizada, reproduzível e rastreável.

# 2. Princípios fundamentais

## 2.1. Ferramenta, não metodologia

O Probe não determina como um desenvolvedor deve construir seus prompts ou avaliar seus modelos.

Ele disponibiliza operações e estruturas que permitem diferentes abordagens de experimentação.

## 2.2. Controle do desenvolvedor

O desenvolvedor é responsável por definir:

- O conteúdo dos prompts.
- Os contextos utilizados.
- As variáveis e suas relações.
- Os conjuntos de perguntas e respostas.
- Os critérios de avaliação.
- Os limites aceitáveis para cada dimensão.

## 2.3. Transparência

As operações devem ser explícitas e rastreáveis.

O Probe não deve realizar transformações sem que o desenvolvedor consiga compreender o que foi feito e qual estado foi utilizado.

## 2.4. Simplicidade operacional

O console deve oferecer operações intuitivas, sem exigir que o usuário memorize estruturas internas complexas.

A interface não deve se transformar em uma linguagem de programação genérica. Seu propósito é facilitar a construção, execução e análise de experimentos com LLMs.

# 3. Objetivos

O Probe deve permitir:

1. Criar e organizar projetos.
2. Construir e editar prompts.
3. Gerenciar variáveis e contextos.
4. Associar arquivos externos aos contextos.
5. Executar conversas e testes individuais.
6. Executar testes em lote.
7. Gerar perguntas alternativas.
8. Avaliar respostas com critérios definidos pelo desenvolvedor.
9. Comparar modelos e configurações.
10. Recuperar estados anteriores.
11. Registrar operações e resultados.
12. Reproduzir experimentos anteriores.

# 4. Estrutura conceitual

## 4.1. Project

Representa o projeto do Probe.

Contém as configurações, os experimentos, os arquivos associados e as referências necessárias para organizar o trabalho.

Um projeto é inicializado com:

```bash
probe init
```

Para abrir um projeto existente:

```bash
probe .
```

O comando deve identificar o manifesto do projeto, inicializar o ambiente e recuperar a sessão anterior.

## 4.2. Experiment

Representa uma configuração de experimentação.

Define os elementos utilizados para executar um conjunto de testes, incluindo:

- Prompt.
- Variáveis.
- Contextos fixos.
- Variáveis parametrizadas.
- Modelos.
- Iterações.
- Critérios de avaliação.

Um experimento pode ser executado novamente sem precisar reconstruir manualmente sua configuração.

## 4.3. Session

Representa o ambiente de trabalho do desenvolvedor.

Armazena o estado atual de exploração, as alterações realizadas e o contexto de interação com o Probe.

A sessão permite interromper o trabalho e retomá-lo posteriormente.

## 4.4. Run

Representa uma execução realizada pelo Probe.

Cada execução deve preservar os elementos utilizados naquele momento, incluindo:

- Prompt efetivamente utilizado.
- Valores das variáveis.
- Arquivos e conteúdos associados.
- Configuração do modelo.
- Parâmetros de execução.
- Respostas produzidas.

## 4.5. Snapshot

Representa uma cópia imutável do conteúdo utilizado em uma execução.

O snapshot garante que alterações posteriores nos arquivos originais não modifiquem retroativamente o conteúdo de uma execução anterior.

## 4.6. Test case

Representa uma unidade de teste reproduzível, composta pelos contextos, entradas e referências necessários para avaliar determinado comportamento.

# 5. Ambiente interativo

O console é a interface central do Probe.

Ele deve funcionar como um ambiente interativo de exploração, permitindo que o desenvolvedor consulte e modifique recursos sem precisar conhecer a implementação interna da ferramenta.

A interface deve distinguir quatro tipos de interação:

- **Consulta:** uma expressão isolada exibe seu resultado.
- **Atribuição:** modifica o estado de trabalho.
- **Comando:** executa uma operação.
- **Comentário:** registra uma anotação em linguagem natural.

Exemplo de consulta:

```python
history.vars.o_que_voce_sabe --id 4
```

O resultado é exibido diretamente no console, sem necessidade de utilizar `print`.

Exemplo de atribuição:

```python
vars.pergunta = ["Onde você estava naquela noite?"]
```

Exemplo de operação:

```python
history.config.analise.append("./nova_dimensao.json")
```

Exemplo de comentário:

```text
Esse modelo apresentou os melhores resultados até agora.
Se houver regressão, considerar o retorno à configuração anterior.
```

Comentários não devem alterar prompts ou contextos. São anotações associadas ao ambiente de trabalho.

# 6. Objetos globais e organização dos recursos

O Probe disponibiliza objetos globais para organizar o acesso aos seus recursos.

Essa estrutura reduz a necessidade de memorizar diferentes mecanismos de acesso e evita conflitos entre nomes internos e variáveis criadas pelo desenvolvedor.

## 6.1. Objetos principais

| Objeto | Responsabilidade |
|---|---|
| `prompt` | Prompt ativo |
| `vars` | Variáveis e contextos atuais |
| `responses` | Respostas geradas |
| `history` | Interface de acesso aos dados persistidos |
| `models` | Modelos disponíveis |
| `experiments` | Experimentos cadastrados |

Os nomes e as operações específicas ainda podem evoluir.

## 6.2. Variáveis e contextos

As variáveis são identificadas no prompt por delimitadores:

```python
prompt = """
Você é um personagem.

{{o_que_voce_sabe}}
{{possiveis_respostas}}
{{pergunta}}
"""
```

O Probe identifica as variáveis utilizadas e exige que suas chaves estejam cadastradas.

Exemplo:

```python
vars.o_que_voce_sabe = "./o_que_voce_sabe.var"

vars.possiveis_respostas = [
    "Resposta 1",
    "Resposta 2"
]

vars.pergunta = [
    "Onde você estava naquela noite?",
    "Você conhecia Ricardo?"
]
```

Uma variável pode conter:

- Strings.
- Listas.
- Objetos.
- Estruturas de dados.
- Referências a arquivos externos.
- Conteúdos vazios.

O Probe não precisa compreender semanticamente o conteúdo. A interpretação pertence ao desenvolvedor.

## 6.3. Operações sobre variáveis

O desenvolvedor pode consultar e modificar variáveis diretamente.

```python
vars.pergunta
```

```python
vars.pergunta = ["Onde você estava?"]
```

```python
vars.pergunta.append("Você conhecia Ricardo?")
```

A operação `append()` deve possuir comportamento documentado e previsível conforme o tipo de conteúdo.

Ela representa uma operação de acréscimo, não necessariamente o comportamento convencional de uma lista Python.

A semântica exata para cada tipo deve ser definida na implementação.

# 7. Persistência e histórico

## 7.1. O objeto history

O objeto `history` funciona como interface unificada para acessar os dados persistidos pelo Probe.

Tudo que estiver armazenado no banco, seja histórico ou não, deve estar acessível por meio dessa estrutura.

Exemplos:

```python
history.config
history.prompt
history.vars
history.models
history.experiments
history.responses
history.runs
history.sessions
history.snapshots
```

O desenvolvedor não precisa memorizar se determinado recurso está em `globals`, `constants`, `settings` ou outra estrutura.

A regra é simples:

**Se o Probe persiste o dado, ele pode ser acessado pelo history.**

Essa organização é uma interface lógica. Não significa que todos os dados precisem estar na mesma tabela ou estrutura física do banco.

## 7.2. Persistência não significa imutabilidade

Estar armazenado no `history` não significa que um recurso seja imutável.

Os recursos possuem regras próprias de alteração.

Exemplos:

```python
history.config
history.config.analise.append("./nova_dimensao.json")
```

Um prompt pode estar persistido e continuar editável.

Uma configuração pode ser modificada e persistida novamente.

Já um snapshot associado a uma execução deve permanecer imutável para garantir a reprodução do experimento.

## 7.3. Consulta histórica

O acesso a versões anteriores deve ser direto:

```python
history.prompt --id 3

history.vars.o_que_voce_sabe --id 4

history.config --id 2
```

O console exibe o conteúdo correspondente à consulta.

## 7.4. Registro de operações

Operações bem-sucedidas que alteram dados persistidos devem ser registradas.

Operações recusadas por erro não devem gerar registros no histórico.

Exemplo:

```python
history.config.analise.nao_existe.append("./nova_dimensao.json")
```

Se o atributo não existir, o Probe apresenta uma mensagem de erro, mas não registra a tentativa como uma alteração.

A saída do console e o histórico persistente possuem finalidades distintas.

O histórico deve representar operações efetivamente realizadas e estados válidos, não tentativas malsucedidas.

## 7.5. Rollback e recuperação

O desenvolvedor pode recuperar versões anteriores sem apagar o histórico.

Exemplo:

```text
rollback prompt --id 4
```

A operação recupera o conteúdo da versão 4 como estado de trabalho atual.

O rollback não deve sobrescrever automaticamente o arquivo original nem apagar versões posteriores.

A recuperação deve ser registrada como uma nova operação.

# 8. Arquivos e snapshots

O Probe permite associar arquivos externos às variáveis e aos contextos.

É necessário distinguir:

- **File:** referência a um arquivo externo.
- **Working state:** conteúdo atual em edição.
- **Saved file:** conteúdo gravado no arquivo externo.
- **Snapshot:** cópia imutável utilizada em uma execução.

O desenvolvedor pode trabalhar com arquivos externos ou fornecer diretamente conteúdos em formato de string.

O Probe não deve criar arquivos automaticamente apenas porque recebeu uma string.

Alterações no estado de trabalho não devem sobrescrever automaticamente os arquivos originais.

Cada execução deve preservar o conteúdo exato utilizado, independentemente de alterações posteriores nos arquivos externos.

# 9. Experimentação e chat

O ambiente de chat permite executar interações individuais e testes em lote.

## 9.1. Chat individual

Permite conversar com o modelo utilizando o prompt e os contextos atuais.

É utilizado principalmente durante o desenvolvimento e a exploração inicial do comportamento.

## 9.2. Testes em lote

O comando:

```bash
chat test
```

executa o experimento configurado.

O Probe percorre todas as combinações das variáveis parametrizadas, mantendo fixos os contextos definidos como constantes.

Exemplo:

```python
vars.o_que_voce_sabe = "./o_que_voce_sabe.var"

vars.possiveis_respostas = [
    "Resposta 1",
    "Resposta 2",
    "Resposta 3"
]

vars.pergunta = [
    "Onde você estava?",
    "Você conhecia Ricardo?",
    "Por que não compareceu?"
]
```

Nesse exemplo:

- `o_que_voce_sabe` permanece fixo.
- `possiveis_respostas` é percorrida.
- `pergunta` é percorrida.

São produzidas nove combinações.

O total de execuções corresponde ao produto das opções das variáveis parametrizadas, considerando também as iterações configuradas.

## 9.3. Múltiplos contextos

O desenvolvedor pode cadastrar diferentes contextos e configurar quais dimensões devem variar durante um experimento.

Em cenários específicos, basta executar:

```bash
chat test
```

Em experimentos com múltiplos contextos, o desenvolvedor pode selecionar explicitamente os conjuntos e intervalos que deseja explorar.

A seleção deve permitir índices individuais e intervalos.

Exemplos:

```bash
chat test --possiveis_respostas 0
```

```bash
chat test --possiveis_respostas 0,2,10
```

```bash
chat test --o_que_voce_sabe 0-3 --possiveis_respostas 10-14
```

A seleção deve ser registrada com os conteúdos efetivamente utilizados, e não somente com os índices.

## 9.4. Geração de perguntas similares

O comando:

```bash
chat similar "Onde você estava naquela noite?"
```

permite gerar perguntas alternativas a partir de uma pergunta original.

Também é possível selecionar perguntas de uma variável:

```bash
chat similar --pergunta 0-10
```

A geração de perguntas e a execução dos testes são operações independentes.

O desenvolvedor deve poder revisar, editar, excluir e acrescentar perguntas antes de utilizá-las nos testes.

## 9.5. Acréscimo temporário de entrada

A opção `--append` pode permitir acrescentar conteúdo à entrada de uma execução sem modificar o prompt original.

Exemplo:

```bash
chat test --append "Onde você estava naquela noite?"
```

A semântica exata dessa operação deve ser definida na implementação.

# 10. Avaliação das respostas

A avaliação é uma etapa independente da geração das respostas.

O Probe deve permitir analisar as respostas geradas com critérios definidos pelo desenvolvedor.

## 10.1. Resposta ideal

A análise utiliza respostas ideais como referência.

Essas respostas devem estar previamente cadastradas e associadas às perguntas ou aos casos correspondentes.

O desenvolvedor não precisa inseri-las novamente a cada análise, desde que a associação esteja disponível.

Caso não exista uma resposta ideal associada, o Probe deverá solicitar a referência necessária antes de executar a análise.

## 10.2. Dimensões iniciais

### Fidelidade ao conhecimento

Avalia se o modelo respeita as informações disponíveis no contexto.

Verifica se inventa fatos, contradiz informações ou revela conhecimento que não deveria possuir.

### Coerência comportamental

Avalia se a resposta atende ao que foi perguntado e apresenta o conteúdo essencial esperado.

Não exige reprodução literal da resposta ideal.

### Similaridade da resposta

Avalia a proximidade semântica entre a resposta gerada e a referência ideal.

É uma dimensão complementar, não uma medida absoluta de qualidade.

## 10.3. Critérios e thresholds

Cada dimensão pode possuir critérios e limites definidos pelo desenvolvedor.

O Probe não deve impor uma pontuação global automática nem determinar universalmente o que representa uma boa resposta.

Os resultados devem apresentar individualmente:

- Pontuação.
- Threshold.
- Indicador de aprovação ou alerta.
- Justificativa da avaliação.

A avaliação por LLM é probabilística e deve ser interpretada como uma estimativa, não como verdade objetiva.

# 11. Fluxo de análise

A análise pode ser executada separadamente ou como parte do teste.

### Execução sem análise

```bash
chat test
```

Gera as respostas e registra a execução.

### Análise da última execução

```bash
chat analise --last
```

Recupera a última execução e realiza a análise sem gerar novamente as respostas.

### Execução seguida de análise

```bash
chat test --analise
```

Executa os testes e inicia a análise ao terminar.

A análise deve ser registrada como uma operação independente, associada à execução original.

Isso permite analisar novamente o mesmo conjunto de respostas utilizando outros critérios ou modelos avaliadores, sem repetir a geração.

# 12. Histórico visual e rastreabilidade

O Probe deve apresentar visualmente as operações realizadas no console.

A biblioteca `rich.console` é uma candidata para essa camada.

O console deve distinguir visualmente:

- Comandos.
- Comentários.
- Consultas.
- Alterações.
- Execuções.
- Resultados.
- Mensagens de erro.

A representação visual deve ser separada do registro estruturado dos eventos.

O registro interno deve preservar informações como:

- Tipo de operação.
- Conteúdo.
- Data e horário.
- Recurso afetado.
- Estado resultante.
- Referência à execução ou sessão correspondente.

O histórico persistente não deve ser confundido com a saída visual do console.

# 13. Arquitetura tecnológica

A primeira versão pode ser desenvolvida inteiramente em Python.

Tecnologias candidatas:

| Tecnologia | Utilização |
|---|---|
| Python | Linguagem principal |
| prompt_toolkit | Console interativo |
| Rich | Formatação e apresentação |
| SQLite | Persistência local |
| Sistema de arquivos | Snapshots e arquivos associados |

A arquitetura interna deve manter responsabilidades separadas, mesmo que a implementação permaneça em um único processo.

Possíveis módulos:

```text
probe/
├── core/
├── engine/
├── execution/
├── evaluation/
├── session/
├── persistence/
├── snapshots/
├── adapters/
└── cli/
```

A separação facilita a evolução do projeto sem introduzir complexidade distribuída prematuramente.

# 14. Monitoramento futuro

O monitoramento é uma evolução futura do Probe.

A proposta é aproveitar os mecanismos de execução e avaliação para acompanhar o comportamento de modelos em ambientes externos.

Essa evolução poderá exigir:

- Execuções recorrentes.
- Integrações externas.
- Histórico de comportamento.
- Alertas.
- Comparação de resultados ao longo do tempo.

O monitoramento não deve determinar a arquitetura inicial da ferramenta.

# 15. Filosofia de desenvolvimento

O Probe deve crescer a partir de necessidades reais de experimentação.

A prioridade é construir uma ferramenta simples, previsível e extensível.

As abstrações devem reduzir o esforço operacional sem retirar do desenvolvedor o controle sobre as decisões experimentais.

O console deve ser suficientemente intuitivo para que o desenvolvedor consiga explorar os recursos sem precisar memorizar detalhes da implementação.

A persistência deve garantir rastreabilidade e reprodução, sem impor imutabilidade a todos os recursos.

A Engine deve executar as operações solicitadas, preservar seus resultados e permitir que o desenvolvedor compreenda como cada resultado foi produzido.

# 16. Estado experimental e pontos em aberto

Os seguintes pontos permanecem sujeitos a definição durante a implementação:

1. Estrutura definitiva do manifesto do projeto.
2. Organização física dos dados persistidos.
3. Semântica completa das operações sobre variáveis e tipos de dados.
4. Mecanismo de identificação de contextos fixos e parametrizados.
5. Organização dos conjuntos de dados e respostas ideais.
6. Semântica final de `chat similar` e `--append`.
7. Estrutura dos critérios e configurações de análise.
8. Convenções definitivas da gramática do console.
9. Estratégia de versionamento e snapshots.
10. Estrutura final dos objetos globais.

Essas definições devem evoluir conforme os primeiros experimentos com a ferramenta, sem antecipar complexidade desnecessária.

---

**Probe — An experiment environment for language model behavior.**