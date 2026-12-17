# 🛡️ DIO Agent — Kali Tool Discovery

Projeto desenvolvido como atividade prática do bootcamp de Cibersegurança da DIO, utilizando como ponto de partida o repositório oficial [DIO Agent](https://github.com/digitalinnovationone/dio-agent).

A proposta consiste em evoluir o agente original por meio da criação de uma nova especialização em Markdown, ensinando-o a pesquisar, identificar e recomendar ferramentas disponíveis no Kali Linux para diferentes atividades de cibersegurança.

## 📌 Sobre o projeto

O DIO Agent é um agente que pode ser especializado por meio de arquivos de instrução, conhecimento e definição de comportamento, sem necessidade de treinamento de um novo modelo de inteligência artificial.

Neste projeto, foi criada a skill **Kali Tool Discovery**, cujo objetivo é transformar o agente em um assistente especializado na descoberta de ferramentas de segurança disponíveis no Kali Linux.

A especialização permite que o agente compreenda a necessidade apresentada pelo usuário, pesquise ferramentas na internet, consulte documentações oficiais, compare alternativas e recomende soluções adequadas ao cenário.

### 🎯 Objetivos da especialização

- 🔎 Encontrar ferramentas do Kali Linux para atividades específicas de cibersegurança.
- 🌐 Pesquisar informações atualizadas na internet.
- 📚 Priorizar documentações oficiais e fontes confiáveis.
- ⚖️ Comparar ferramentas com funcionalidades semelhantes.
- ⚙️ Explicar funcionalidades, requisitos e limitações.
- 💻 Orientar a instalação e utilização básica das ferramentas.
- 🔐 Considerar o contexto e a autorização antes de sugerir procedimentos.

## 🧩 Skill desenvolvida

### Kali Tool Discovery

**Identificador:** `kali-tool-discovery`

A skill foi desenvolvida para auxiliar estudantes e profissionais de cibersegurança na identificação de ferramentas adequadas para diferentes necessidades.

O agente segue um processo estruturado:

1. 📝 **Entender a necessidade:** identificar a atividade, o objetivo e o ambiente em que a ferramenta será utilizada.
2. 🔍 **Pesquisar ferramentas:** buscar alternativas disponíveis no Kali Linux e consultar suas documentações.
3. 🔬 **Analisar as opções:** verificar funcionalidades, disponibilidade, requisitos e limitações.
4. ⚖️ **Comparar alternativas:** avaliar qual ferramenta atende melhor à necessidade apresentada.
5. 🛠️ **Orientar a utilização:** apresentar instruções e exemplos de uso fundamentados na documentação.
6. 📊 **Apresentar os resultados:** organizar as informações e disponibilizar as fontes consultadas.

A skill também estabelece diretrizes para priorizar atividades educacionais, defensivas e testes em ambientes autorizados.

## 🧰 Tecnologias e recursos utilizados

- 📝 **Markdown:** criação das instruções e documentação.
- 🤖 **DIO Agent:** projeto utilizado como base.
- ⚡ **Hermes:** harness utilizado para executar o agente.
- 🐉 **Kali Linux:** ambiente de referência para as ferramentas pesquisadas.
- 🌐 **Pesquisa na Web:** consulta de ferramentas, funcionalidades e documentações oficiais.

## 🚀 Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoP-Melo/skill-kali-tool-discovery
```

### 2. Acessar a pasta

```bash
cd skill-kali-tool-discovery
```

### 3. Preparar o ambiente

Instale e configure o Hermes seguindo as instruções oficiais do projeto DIO Agent e da documentação do harness.

### 4. Executar o agente

Abra o terminal do VS Code diretamente na pasta do projeto e execute:

```bash
hermes
```

O agente deverá carregar as instruções e especializações disponíveis no projeto, conforme a configuração do harness.

## 📸 Demonstrações e evidências

### 🔎 Pesquisa de ferramentas

![Pesquisa de ferramentas](docs/image-1.png)

### 🛠️ Recomendação de uso da ferramenta

![Recomendação de uso da ferramenta](docs/image-2.png)

## 🧪 Origem e créditos

Este projeto foi desenvolvido a partir do repositório oficial [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent), disponibilizado pela Digital Innovation One (DIO).

A estrutura original foi utilizada como base para a atividade prática do bootcamp de Cibersegurança. A contribuição deste projeto consiste na criação e integração da especialização Kali Tool Discovery.

O projeto original e seus respectivos créditos permanecem reconhecidos.

---

🛡️ **Projeto desenvolvido para fins educacionais durante o Bootcamp de Cibersegurança da DIO.**