# Probe                                                                                                                              
                                                                                                                                             
                      █████                                                                                                                  
                      ██████                                                                                                                 
                  ████ ████ ███                                                                                                              
               ███      █      ███               ██       ████████████                                  ████                                 
        ███████         █▒        ███████         █       ███████████████                               ████                                 
        ██████          █▒         ██████         █       ████       █████                              ████                                 
         ████████       █        ████████         █       ████        █████ ██████████   ██████████     ████ █████████       ██████████      
          █      ███    ██   ████     █           █       ████        █████ ██████████ ██████████████   ████████████████   ██████████████    
          █          ████████         █           █       █████    ███████  ██████    █████      █████  █████      █████  █████      █████   
          █           ██████          █           █       ███████████████   █████    ▒████        ████  ████        █████ ████████████████   
          █        ██  ███  ███       █           █       ███████████       ████     ▒████        ████  ████        █████▓████████████████   
          ██   ███      █      ████  ▓██          █       ████              ████      █████      █████  █████       ████  █████              
        ██████          █▒         ██████         █       ████              ████       ██████████████   ████████████████   ██████████████    
        ██████          █▒         ██████         █       ████              █████        ██████████     ████ █████████       ██████████      
         ███  ███       █       ███  ███         ██                                                                                          
                  ███   ██   ███                                                                                                             
                     ███████                                                                                                                 
                      █████                                                                                                                  
                        ██                   
                        
Probe é um framework de código aberto para experimentar, testar e avaliar Modelos de Linguagem de Grande Escala (LLMs). Ele permite que desenvolvedores validem respostas de modelos, meçam a consistência comportamental, comparem configurações e monitorem a qualidade de aplicações de IA por meio de critérios de avaliação personalizáveis.


**Documento de visão e arquitetura do produto**

Versão conceitual: 0.1

---

# 1. Visão geral

O Probe é um framework de experimentação, avaliação e monitoramento comportamental de aplicações que utilizam Large Language Models (LLMs).

Seu objetivo é permitir que desenvolvedores testem sistematicamente modelos, prompts e aplicações baseadas em IA, verificando se as respostas produzidas estão de acordo com o conhecimento disponível, o comportamento esperado e os critérios de qualidade definidos.

O Probe busca resolver um problema recorrente no desenvolvimento de aplicações com LLMs: a dificuldade de garantir que o comportamento de um modelo continue adequado ao longo do tempo.

Uma aplicação pode funcionar corretamente durante o desenvolvimento e apresentar comportamentos inesperados após alterações em prompts, modelos, parâmetros, contextos ou dados de entrada.

O Probe permite criar experimentos reproduzíveis, executar múltiplas iterações, comparar resultados e identificar possíveis problemas.

Além dos testes manuais, permite integrar avaliações a processos automatizados, possibilitando monitorar continuamente a qualidade das aplicações.

## 1.1 Objetivos

- Experimentar diferentes modelos e configurações.
- Avaliar respostas geradas por LLMs.
- Identificar alucinações e inconsistências.
- Verificar a fidelidade das respostas ao conhecimento disponível.
- Avaliar a coerência com comportamentos esperados.
- Identificar regressões após alterações em prompts ou modelos.
- Comparar diferentes versões de prompts e modelos.
- Automatizar a preparação de dados para testes.
- Integrar avaliações a pipelines externos.
- Monitorar continuamente o comportamento de aplicações em produção.

# 2. Principais funcionalidades

O Probe será organizado em torno de cinco capacidades principais.

## 2.1 Experimentação

Permite executar experimentos com diferentes modelos, prompts, parâmetros e conjuntos de dados.

Um experimento pode definir:

- Modelo utilizado.
- Prompt principal.
- Instruções complementares.
- Contexto disponibilizado.
- Perguntas ou entradas.
- Respostas de referência.
- Quantidade de iterações.
- Dimensões de avaliação.
- Parâmetros de execução.

O desenvolvedor poderá executar o mesmo experimento em diferentes modelos ou configurações e comparar os resultados.

## 2.2 Avaliação multidimensional

O Probe não deve depender exclusivamente da comparação entre uma resposta produzida e uma resposta ideal.

A qualidade de uma resposta pode ser analisada por diferentes dimensões.

### Dimensões nativas iniciais

**Fidelidade ao conhecimento**

Avalia se a resposta respeita as informações disponíveis, evitando invenções, contradições e revelações indevidas.

**Similaridade com a resposta**

Avalia se a resposta preserva o conteúdo semântico essencial de uma resposta de referência.

Não exige correspondência literal de palavras ou frases.

**Coerência comportamental**

Avalia se a resposta apresenta o comportamento esperado diante da pergunta e do contexto.

Verifica, por exemplo, se o modelo reconhece suas limitações, evita especulações indevidas e responde adequadamente à situação.

### Dimensões personalizadas

O usuário poderá:

- Criar novas dimensões.
- Editar dimensões existentes.
- Ativar ou desativar dimensões.
- Excluir dimensões personalizadas.
- Configurar descrições e instruções de avaliação.
- Definir pesos e critérios específicos, quando aplicável.

Exemplos:

| Dimensão | Aplicação |
|---|---|
| Clareza | Assistentes virtuais |
| Objetividade | Atendimento ao cliente |
| Precisão técnica | Assistentes especializados |
| Segurança | Aplicações sensíveis |
| Consistência da personalidade | Personagens virtuais |
| Coerência temporal | Sistemas de diálogo |
| Adequação ao contexto | Agentes de IA |

As dimensões nativas deverão possuir configurações padrão, mas não deverão limitar a personalização.

## 2.3 Testes de regressão

Permite executar novamente conjuntos de testes para identificar alterações indesejadas no comportamento dos modelos.

Exemplos:

- Verificar se uma mudança de prompt prejudicou respostas anteriores.
- Comparar dois modelos utilizando os mesmos testes.
- Identificar perda de fidelidade ao conhecimento.
- Detectar mudanças na interpretação de instruções.
- Comparar diferentes versões de configurações.

Os resultados devem preservar as informações sobre as versões utilizadas em cada execução.

## 2.4 Monitoramento comportamental

Permite avaliar continuamente interações reais de uma aplicação.

O desenvolvedor poderá selecionar perguntas e respostas produzidas por usuários da plataforma, fornecer os contextos correspondentes e submetê-las ao Probe para avaliação.

Exemplos:

- Monitorar a qualidade de um assistente virtual.
- Avaliar respostas de um chatbot de atendimento.
- Verificar a consistência de agentes especializados.
- Identificar alucinações em interações reais.
- Detectar mudanças no comportamento após atualizações de modelos.

O monitoramento pode utilizar amostras de interações armazenadas pela aplicação.

O Probe não precisa coletar diretamente as interações. A aplicação ou um processo externo pode preparar os dados e fornecê-los ao experimento.

## 2.5 Comparação de resultados

O Probe deverá permitir comparar:

- Modelos diferentes.
- Versões de prompts.
- Configurações de parâmetros.
- Dimensões de avaliação.
- Resultados históricos.
- Execuções diferentes do mesmo experimento.

O objetivo é fornecer evidências para que o desenvolvedor consiga identificar qual configuração apresenta o comportamento mais adequado.

# 3. Estrutura de um experimento

Um experimento representa uma unidade de avaliação.

Ele reúne as informações necessárias para preparar entradas, executar modelos e avaliar os resultados.

Exemplo conceitual:

```yaml
experiment:
  name: customer_assistant
  description: Avaliação do assistente de atendimento

model:
  provider: openai
  name: gpt-4o-mini
  temperature: 0.3

prompt:
  file: prompts/assistant.txt

data:
  prepare:
    language: python
    script: scripts/prepare_data.py

iterations: 5

evaluation:
  profile: virtual_assistant
  dimensions:
    - knowledge_fidelity
    - answer_similarity
    - behavioral_coherence
```

A estrutura deverá permitir configurações simples por padrão e personalizações mais avançadas quando necessárias.

# 4. Preparação dinâmica de dados

Uma funcionalidade importante do Probe será permitir que scripts preparem os dados utilizados nos experimentos.

Isso possibilita utilizar informações dinâmicas, sem precisar cadastrar manualmente todas as perguntas e contextos.

Por exemplo:

1. Um script consulta uma API.
2. Outro script consulta um banco de dados.
3. Os dados são transformados em casos de teste.
4. O Probe recebe os casos preparados.
5. O experimento é executado.

Os scripts poderão ser escritos em diferentes linguagens, como:

- Python.
- JavaScript / TypeScript.
- PHP.
- Outras linguagens suportadas pelo runtime.

Exemplo de estrutura:

```text
probe/
├── probe.yaml
├── experiments/
│   └── customer_assistant.yaml
├── prompts/
│   └── assistant.txt
├── tests/
├── scripts/
│   ├── python/
│   │   └── prepare_data.py
│   ├── javascript/
│   │   └── transform_data.js
│   └── sql/
│       └── customer_data.sql
└── results/
```

O Engine não deverá precisar conhecer a implementação interna de cada script.

A comunicação deverá ocorrer por contratos independentes da linguagem, preferencialmente utilizando JSON.

Os scripts recebem os dados necessários e devolvem resultados estruturados.

# 5. Integração com ferramentas externas

O Probe não tem como objetivo substituir ferramentas de orquestração, agendamento ou automação.

Ferramentas externas continuam responsáveis por decidir quando executar um experimento.

O Probe é responsável por preparar e executar os experimentos.

Exemplos de ferramentas que poderão integrá-lo:

- Apache Airflow.
- Cron.
- Jenkins.
- GitHub Actions.
- Prefect.
- Dagster.
- Outros sistemas capazes de executar processos externos.

### Exemplo de execução com Airflow

Imagine que uma aplicação de atendimento receba novas interações continuamente.

A cada hora, o Airflow poderá:

1. Consultar as interações recentes.
2. Preparar os dados de avaliação.
3. Executar o Probe com uma configuração específica.
4. Armazenar os resultados.
5. Continuar o pipeline conforme o resultado da execução.

Exemplo:

```bash
probe test --config experiments/customer_assistant.yaml
```

O Probe deverá retornar um código de saída apropriado para indicar sucesso ou falha, além de disponibilizar os resultados produzidos.

Essa arquitetura permite utilizar o Probe em processos automatizados sem exigir que o desenvolvedor abra a ferramenta e execute testes manualmente.

**Princípio arquitetural:** ferramentas externas decidem quando executar; o Probe decide como preparar, executar e avaliar os experimentos.

# 6. Arquitetura conceitual

A arquitetura deverá separar responsabilidades para permitir evolução independente dos componentes.

## 6.1 Engine

Núcleo responsável pela execução dos experimentos.

Responsabilidades:

- Interpretar configurações.
- Gerenciar execuções e iterações.
- Coordenar adapters.
- Executar avaliações.
- Consolidar métricas.
- Gerar resultados.
- Controlar erros e estados de execução.

## 6.2 CLI

Interface de linha de comando.

Permite criar, configurar, executar e consultar experimentos.

Deverá oferecer tanto comandos diretos quanto um ambiente interativo.

## 6.3 SDKs

Bibliotecas específicas para diferentes linguagens.

Possibilitam utilizar o Probe em aplicações sem exigir que o desenvolvedor implemente toda a comunicação com o Engine.

Possíveis SDKs:

- Python.
- Node.js.
- PHP.
- Outras linguagens futuramente.

## 6.4 ModelAdapter

Contrato responsável por integrar diferentes provedores e modelos.

O desenvolvedor poderá implementar seu próprio adapter quando o modelo ou serviço desejado não estiver disponível nativamente.

Exemplo conceitual em Python:

```python
from probe import ModelAdapter

class CustomModelAdapter(ModelAdapter):

    def __init__(self, config):
        self.client = MyLLMClient(config)

    def generate(self, prompt, context):
        return self.client.generate(
            prompt=prompt,
            context=context
        )
```

O Engine deverá utilizar um contrato comum, independentemente do provedor.

## 6.5 Evaluator

Responsável por avaliar respostas conforme as dimensões configuradas.

Um avaliador poderá utilizar:

- Outro LLM.
- Regras convencionais.
- Scripts personalizados.
- Serviços externos.

O mecanismo de avaliação não deverá ficar acoplado ao Engine.

## 6.6 Hooks

Permitem executar scripts em eventos específicos da execução.

Exemplos de eventos:

- `before_execution`
- `after_generation`
- `before_evaluation`
- `after_evaluation`
- `on_failure`

Os hooks possibilitam validações, transformações, enriquecimento de dados e cálculos personalizados.

A execução deverá possuir controle de erros, timeouts e isolamento adequado.

# 7. Desacoplamento da avaliação

O Probe não deverá possuir um único prompt fixo de avaliação.

O mecanismo de avaliação deverá ser configurável e independente do Engine.

A estrutura deverá separar:

**Dimensão:** o que queremos avaliar.

**Avaliador:** como a dimensão será avaliada.

**Perfil de avaliação:** conjunto de dimensões e avaliadores utilizados em determinado cenário.

Exemplo conceitual:

```json
{
  "id": "behavioral_coherence",
  "name": "Coerência Comportamental",
  "description": "Avalia se a resposta apresenta o comportamento esperado.",
  "evaluator": {
    "type": "llm",
    "prompt": "evaluators/behavioral_coherence.txt",
    "model": "gpt-4o-mini"
  }
}
```

O usuário poderá modificar o prompt, trocar o modelo avaliador ou substituir o mecanismo por uma implementação própria.

O sistema deverá preservar a versão das dimensões e dos avaliadores utilizados em cada execução.

Isso é fundamental para comparar resultados históricos corretamente.

# 8. Perfis de avaliação

Um perfil reúne dimensões e avaliadores adequados a determinado tipo de aplicação.

Exemplos:

**Assistente virtual**
- Fidelidade ao conhecimento.
- Similaridade com a resposta.
- Coerência comportamental.
- Clareza.
- Objetividade.

**Agente especializado**
- Precisão técnica.
- Fidelidade às fontes.
- Consistência contextual.
- Segurança.

**Personagem virtual**
- Fidelidade ao conhecimento.
- Coerência comportamental.
- Consistência da personalidade.
- Coerência temporal.

Os perfis deverão funcionar como configurações reutilizáveis, evitando que o desenvolvedor precise configurar todas as dimensões para cada experimento.

# 9. Interface de linha de comando

O Probe deverá oferecer uma experiência simples e interativa.

Ao executar:

```bash
probe
```

O usuário entra em um terminal interativo, semelhante à experiência de clientes de banco de dados como o MySQL.

Exemplo:

```text
Probe v0.1.0

Project: customer-assistant
Model: gpt-4o-mini

probe>
```

Também deverá aceitar comandos diretamente:

```bash
probe test
probe preview
probe prompt list
probe test list
probe workflow run customer_assistant
```

## 9.1 Comandos previstos

| Comando | Responsabilidade |
|---|---|
| `init` | Inicializar um projeto |
| `config` | Configurar o projeto |
| `prompt` | Criar, listar, editar e selecionar prompts |
| `test` | Criar, listar e executar testes |
| `chat` | Experimentar interativamente com um modelo |
| `preview` | Visualizar resultados |
| `help` | Exibir ajuda |
| `exit` | Encerrar o ambiente interativo |

Os comandos deverão oferecer orientação contextual.

Por exemplo, se o usuário tentar executar um experimento sem configurar um modelo, o Probe deverá explicar o problema e indicar como resolvê-lo.

A experiência inicial deverá priorizar simplicidade, permitindo que um desenvolvedor execute seu primeiro teste em poucos minutos.

## 9.2 Ambiente de chat

O comando `chat` permitirá experimentar diretamente com um modelo utilizando o prompt e o contexto selecionados.

O ambiente deverá permitir:

- Conversar com o modelo.
- Testar instruções complementares.
- Criar e experimentar subprompts.
- Modificar configurações.
- Salvar interações como cenários de teste.
- Reutilizar conversas em experimentos.

Os subprompts poderão ser inseridos em posições específicas de um prompt principal utilizando placeholders.

Exemplo:

```text
Você é um assistente especializado.

{{subprompt1}}

{{subprompt2}}
```

O Probe será responsável por compor os blocos antes da execução.

As mensagens deverão preservar sua estrutura e seus papéis, como system, developer e user, em vez de serem concatenadas indiscriminadamente em uma única string.

# 10. Versionamento e histórico

O Probe deverá manter histórico das configurações utilizadas em experimentos.

Informações importantes:

- Versão do modelo.
- Versão do prompt.
- Versão dos subprompts.
- Parâmetros de geração.
- Versões das dimensões.
- Versões dos avaliadores.
- Dados de entrada.
- Resultados das avaliações.

Isso permitirá reproduzir experimentos e identificar se mudanças no resultado vieram da aplicação, dos dados ou do próprio mecanismo de avaliação.

# 11. Resultados e relatórios

Cada execução deverá gerar resultados estruturados.

O relatório poderá apresentar:

- Quantidade de perguntas executadas.
- Quantidade de iterações.
- Médias por dimensão.
- Resultados por pergunta.
- Respostas individuais.
- Respostas sinalizadas.
- Quantidade de ocorrências por tipo de problema.
- Comparações com execuções anteriores.

As flags devem indicar respostas que merecem investigação, não necessariamente erros definitivos.

Uma resposta sinalizada pode indicar problemas no modelo, no prompt, nos dados, no avaliador ou na própria referência utilizada.

As métricas produzidas por avaliadores baseados em LLM devem ser interpretadas como estimativas, e não como verdades absolutas.

# 12. Estratégia de implementação

O desenvolvimento deverá acontecer em etapas.

## Fase 1 — Protótipo em Python

Objetivo: validar o funcionamento e a experiência de uso.

Implementar:

- Engine de execução.
- ModelAdapter.
- Avaliação multidimensional.
- Dimensões nativas.
- Dimensões personalizadas básicas.
- Prompts e subprompts.
- Testes e iterações.
- Resultados estruturados.
- CLI interativa.
- Preparação de dados por scripts.
- Execução de scripts externos.

Nesta fase, priorizar simplicidade e validação dos conceitos.

## Fase 2 — Consolidação dos contratos

Definir contratos independentes da linguagem:

- Comunicação entre Engine e adapters.
- Comunicação com scripts externos.
- Estrutura dos experimentos.
- Estrutura das avaliações.
- Estrutura dos resultados.
- Contratos dos SDKs.

O objetivo é evitar que a implementação em Python se torne uma dependência conceitual da arquitetura definitiva.

## Fase 3 — Implementação em Go

Após validar o protótipo, desenvolver a implementação de produção em Go.

Motivações:

- Distribuição como executável independente.
- Facilidade de integração com diferentes linguagens.
- Concorrência.
- Boa estrutura para execução de processos externos.
- Facilidade de empacotamento e distribuição.

A arquitetura pretendida será:

```text
              SDKs
        Python | Node | PHP
               |
               v
          Probe Engine
               |
       +-------+-------+
       |       |       |
    Models  Evaluators Scripts
```

O Engine poderá operar localmente ou, futuramente, como serviço.

## Fase 4 — Expansão

Possíveis funcionalidades futuras:

- Mais SDKs.
- Mais provedores de modelos.
- Avaliadores personalizados.
- Perfis compartilháveis.
- Comparação histórica.
- Monitoramento contínuo.
- Relatórios avançados.
- Interface web.
- Execução remota de experimentos.
- Integração com plataformas externas.

# 13. Decisões e princípios arquiteturais

As seguintes decisões orientam o projeto:

1. O Probe é um framework de experimentação e avaliação de aplicações com LLMs, não um orquestrador genérico de workflows.
2. Ferramentas externas são responsáveis pelo agendamento e disparo das execuções.
3. O Engine deve ser independente dos provedores de modelos.
4. O mecanismo de avaliação deve ser desacoplado do Engine.
5. Dimensões nativas devem coexistir com dimensões personalizadas.
6. Desenvolvedores devem poder implementar seus próprios adapters e avaliadores.
7. Scripts de preparação e processamento devem suportar diferentes linguagens.
8. A comunicação entre componentes deve utilizar contratos independentes da linguagem.
9. A CLI deve oferecer comandos diretos e um ambiente interativo.
10. A experiência padrão deve ser simples, mas permitir configurações avançadas.
11. Resultados e configurações devem ser versionados.
12. O protótipo será desenvolvido em Python antes da implementação definitiva em Go.
13. Otimizações como cache deverão ser implementadas quando houver necessidade mensurável, evitando complexidade prematura.

# 14. Posicionamento do produto

O Probe busca oferecer aos desenvolvedores uma maneira sistemática de testar, comparar e monitorar o comportamento de aplicações baseadas em LLMs.

Em vez de depender exclusivamente de testes manuais e avaliações subjetivas, o desenvolvedor poderá definir critérios de qualidade, criar experimentos reproduzíveis e integrar avaliações aos processos de desenvolvimento e produção.

**O objetivo central do Probe é permitir que aplicações baseadas em IA tenham seu comportamento testado e avaliado continuamente, assim como aplicações tradicionais possuem testes automatizados para validar seu funcionamento.**

# 15. Estado de desenvolvimento e natureza experimental

O Probe está em estágio inicial de desenvolvimento. Todas as funcionalidades, propostas, conceitos, decisões arquiteturais e diretrizes descritas neste documento possuem caráter experimental e representam apenas a visão atual do projeto.

Nada do que está documentado deve ser interpretado como uma definição definitiva ou um compromisso de implementação. Ao longo do desenvolvimento, qualquer aspecto poderá ser modificado, ampliado, substituído ou completamente descartado, incluindo funcionalidades, tecnologias, arquitetura, objetivos e até mesmo a própria visão e direcionamento do projeto.

Novas ideias e possibilidades poderão ser incorporadas a qualquer momento, assim como decisões anteriormente estabelecidas poderão deixar de fazer sentido diante de novos aprendizados, experimentações ou necessidades identificadas.

Este documento deve ser entendido como um registro vivo da intenção e das hipóteses atuais para o Probe, e não como uma especificação definitiva do produto.
