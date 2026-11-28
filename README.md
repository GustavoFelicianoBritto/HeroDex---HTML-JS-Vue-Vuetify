# 🦸‍♂️ Projeto HeroDex - Estudo de Vue.js e Vuetify

*Autores: Gustavo Feliciano da Silva Britto e Ana Beatriz Ribeiro*

Este é um projeto de estudo desenvolvido na **Universidade Católica de Pernambuco (UNICAP)**, na disciplina de Engenharia de Software. O objetivo principal é aplicar de forma prática os conhecimentos adquiridos em Vue.js, o framework de componentes Vuetify e o consumo de APIs REST.

O projeto, chamado "HeroDex", consiste em uma aplicação simples que consome um catálogo JSON com os **personagens autorais do Multiverso Nordex** (universo ficcional criado pelos autores, sob o selo "Nordex Studios"), exibe a lista desses personagens e permite ao usuário visualizar detalhes e participar de uma adivinhação de resultado de batalha baseada nos atributos de poder de dois personagens aleatórios.

Na página principal, é possível buscar personagens pelo nome usando o campo de busca. A lista é filtrada conforme o texto é digitado, sem diferenciar letras maiúsculas de minúsculas, e uma mensagem é exibida quando não há heróis correspondentes.

> **⚠️ Atenção:** Este projeto ainda está em sua fase inicial. O foco até o momento foi na lógica e na funcionalidade com Vue.js. Futuras atualizações incluirão melhorias significativas na estilização, adição de componentes estruturais como Header e Footer, e outras funcionalidades para uma experiência de usuário mais completa e robusta.

---

## 📚 O que eu utilizei e aprendi

O desenvolvimento deste projeto foi uma excelente oportunidade para aprofundar meus conhecimentos nas seguintes áreas e tecnologias:

### Tecnologias Utilizadas
*   **HTML5**
*   **JavaScript (ES6+)**
*   **Vue.js 3** (utilizando a *Composition API*)
*   **Vuetify 3** (para a criação rápida de uma interface com componentes prontos)

### Principais Aprendizados

O foco principal foi entender e aplicar os conceitos fundamentais do desenvolvimento front-end moderno:

-   **Consumo de API REST:** Utilização da função `fetch` do JavaScript para buscar dados de uma fonte externa de forma assíncrona (`async/await`).
-   **Reatividade com Vue.js:** Uso de `ref` para criar variáveis reativas que atualizam a interface do usuário automaticamente quando seus valores mudam.
-   **Ciclo de Vida do Vue:** Aplicação do hook `onMounted` para buscar os dados da API assim que o componente é montado na página.
-   **Renderização Condicional e de Listas:** Uso das diretivas `v-if` para exibir elementos condicionalmente (como a mensagem "carregando") e `v-for` para iterar sobre a lista de heróis e renderizá-los.
-   **Manipulação de Eventos:** Utilização do `@click` para capturar interações do usuário, como abrir um modal de detalhes ou escolher um vencedor na batalha.
-   **Componentização com Vuetify:** Experiência prática com um framework de componentes UI, utilizando elementos como `<v-card>`, `<v-btn>`, `<v-dialog>` e `<v-img>` para construir a interface de forma ágil.

---

## 🌐 API Consultada

Os dados vêm de um **catálogo próprio**, elaborado pelos autores: o arquivo JSON reúne os personagens do Multiverso Nordex com descrições, imagens, aparência, vínculos e atributos de poder. A estrutura dos campos (id, name, powerstats, appearance, biography, work, connections) foi inspirada na [Akabab's SuperHero API](https://github.com/akabab/superhero-api), mas o conteúdo é autoral.

-   **Endpoint utilizado:** `https://cdn.jsdelivr.net/gh/GustavoFelicianoBritto/NordexMultiversoDP@v1.0.2/api/all.json`
-   **Repositório do catálogo:** https://github.com/GustavoFelicianoBritto/NordexMultiversoDP
-   **Versão do catálogo:** tag `v1.0.2` (onze personagens)

---

## 🚀 Testar o Projeto

Você pode acessar e testar a versão ao vivo do projeto através do link abaixo:

**>> [CLIQUE AQUI PARA ACESSAR O PROJETO](https://herodex-html-js-vue-vuetify.onrender.com/) <<**

---

## 📄 Documentação de Requisitos (ERS)

O documento de **Especificação dos Requisitos de Software (ERS)** do projeto está disponível na pasta [`docs/`](docs/):

**>> [ERS-Nordex-Universe-v1.0.docx](docs/ERS-Nordex-Universe-v1.0.docx) <<**

O documento segue o modelo de ERS (RUP / IEEE 830) proposto na disciplina de Engenharia de Software e descreve, a partir do código-fonte deste repositório:

| Seção | Conteúdo |
| --- | --- |
| Capa e histórico de revisão | Identificação do projeto, integrantes e versão do documento |
| 1. Introdução | Finalidade, escopo, definições e siglas, referências e visão geral |
| 2. Descrição Geral | Perspectiva do produto, problema resolvido, público-alvo, funcionalidades, restrições, dependências e ambiente |
| 3. Requisitos Específicos | 17 requisitos funcionais (RF), 19 requisitos não funcionais (US, CO, DE, SU), 6 restrições de design (CT), componentes adquiridos, interfaces, licenciamento e padrões |
| 4. Informações de Suporte | Rastreabilidade requisito → código, casos de uso, riscos e limitações, conformidade com o modelo |

Cada requisito possui identificação, descrição, prioridade (Essencial / Importante / Desejável), critério de aceitação e o arquivo do projeto em que está implementado.

> **Aplicação publicada (Render):** https://herodex-html-js-vue-vuetify.onrender.com/

---

## 퓨 Próximos Passos

- [ ] Adicionar um Header e um Footer à aplicação.
- [x] Criar um campo de busca para filtrar os heróis por nome.
- [ ] Melhorar a responsividade e o design geral das páginas.
- [ ] Refatorar o código para melhor organização e manutenibilidade.
- [ ] Adicionar mais funcionalidades à página de batalha.
