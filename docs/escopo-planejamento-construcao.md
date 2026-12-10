# Guia do Calouro CEUMA: escopo, planejamento e construção

Atualizado em 10/12/2026

## Visão geral

O Guia do Calouro CEUMA é um web app leve que mostra ao aluno novato do CEUMA Renascença onde fica cada setor, qual setor resolve cada problema, o que levar e quais regras valem. O protótipo está pronto e publicado em [marciowsz.github.io/prototipoManualdoSobrevivente](https://marciowsz.github.io/prototipoManualdoSobrevivente/).

**Problema.** As entrevistas e a enquete com alunos e setores mostraram três dores:

1. **Onde fica:** NADD, Pronto Atendimento, Coordenação e outros setores são difíceis de achar.
2. **Qual setor resolve o quê:** a CAA e a Central de Matrícula ficam lado a lado e são confundidas. A Coordenação acaba fazendo triagem informal.
3. **Regras e mitos que ninguém explica:** vencimento no 5º dia útil, boleto atrasado não impede prova, renegociação com a Cobrafix, Kit Formando, matrícula online e aba Relatórios do Portal.

**Público.** Aluno que acaba de entrar, não conhece nada do campus e não quer ficar perdido. Usa principalmente o celular.

**Objetivo.** O aluno digita o que precisa ("boleto", "perdi meu celular", "reconhecimento facial") e recebe o setor certo, o local, o horário, o que levar e se dá para resolver online.

**Por que web app.** 66,7% da enquete preferiu "Web App / site leve no navegador". O PDF navegável teve 11% e não permite busca nem mapa interativo.

## Escopo

O protótipo cobre orientação: achar o setor, saber o horário, o caminho e as regras. Não faz nenhum atendimento nem se conecta a sistemas do CEUMA.

### Dentro do escopo

| Funcionalidade | O que entrega |
| --- | --- |
| Busca "O que você precisa resolver?" | Aceita texto com ou sem acento e com maiúsculas. Devolve serviço, setor ou termo do glossário. Sem resultado, indica o Apoio ao Aluno e a lista de setores. |
| Fichas de 11 setores | CAA, Central de Matrícula, Apoio ao Aluno, Coordenação, NADD, Biblioteca, Achados e Perdidos, Segurança, Pronto Atendimento, Estágio e Portal do Aluno. Cada ficha tem local, referência, horário, status "aberto agora", o que levar, o que resolve, o que não resolve e contatos. |
| Status aberto/fechado | Considera dia da semana, turnos, feriados nacionais (incluindo Carnaval, Sexta-feira Santa e Corpus Christi) e a regra do dia 15 da Central de Matrícula. |
| Mapa ilustrativo | SVG esquemático com pontos de referência e "como chegar" passo a passo por setor. |
| Minha 1ª semana | Checklist salvo no próprio aparelho. Funciona mesmo em modo privado, sem salvar. |
| Regras | Mitos × verdades, calculadora do 5º dia útil e glossário com filtro. |
| Emergência | Botão fixo que leva ao Pronto Atendimento e à Segurança. |
| Selo "a confirmar" | Aparece em todo dado que as fontes não confirmam. |

### Fora do escopo

- Login, backend e banco de dados.
- Integração com o Portal do Aluno ou o App Grupo Ceuma.
- Planta real do campus: o mapa é só ilustrativo.
- Totem físico ou aplicativo instalável.
- Valores de taxas: a tabela das fontes está embaralhada e nenhum valor foi atribuído.

### Premissas e restrições

- **Fonte de verdade:** transcrições das entrevistas e documentos em `docs/fontes/`. Nenhum telefone, e-mail, link ou valor foi inventado.
- **Sem instalação:** abre com dois cliques no `index.html`, sem build e sem dependências externas.
- **Mobile-first:** largura mínima de 320 px sem rolagem lateral e áreas de toque de pelo menos 44 px.
- **Linguagem:** português do Brasil, tom acolhedor e direto.

## Planejamento

O trabalho seguiu cinco fases. A construção foi dividida entre dois agentes: um para a Lógica e os dados, outro para o FRONT. Os dois seguiram um contrato único de nomes, o objeto `window.CEUMA`.

1. **Levantamento:** leitura dos 12 documentos e das 2 imagens. Os fatos foram consolidados em `docs/fatos-chave.md`, com o que falta confirmar marcado.
2. **Desenho (brainstorming):** três abordagens comparadas: HTML/CSS/JS puro, React/Vite e PDF navegável. Ficou HTML/CSS/JS puro, sem build. A especificação foi aprovada em 18/11/2026.
3. **Plano de implementação:** contrato de dados e funções, tarefas por agente e critérios de revisão.
4. **Construção com agentes:** Tarefa 1 (Lógica) e Tarefa 2 (FRONT), cada uma revisada antes de seguir.
5. **Integração e verificação:** testes automatizados, navegação em celular e desktop, revisão final, correções e publicação.

### Divisão das tarefas

| Tarefa | Responsável | Arquivos | Entrega |
| --- | --- | --- | --- |
| 1. Lógica | Agente de Lógica | `js/data.js`, `js/logic.js`, `tests/logic.test.js` | Dados dos 11 setores, serviços, mitos, glossário, checklist e mapa. Funções de busca, horário, feriados, 5º dia útil e checklist. Testes. |
| 2. FRONT | Agente de FRONT | `index.html`, `css/styles.css`, `js/app.js` | 8 telas, barra inferior, botão de emergência, selo "a confirmar", modo escuro. |
| 3. Integração | Coordenação (Claude) | todos | Testes passando, navegador sem erros, ajustes de contrato. |

### Critérios de aceite

- A busca acha o mesmo resultado para "matricula", "MATRÍCULA" e "matrícula".
- Busca sem resultado sempre oferece um caminho, nunca uma tela vazia.
- O 5º dia útil está certo quando o dia 1 cai no fim de semana ou há feriado. Exemplo: abril de 2026, com a Sexta-feira Santa em 03/04, vence em 08/04.
- O status "aberto agora" está certo em sábado, domingo, fora do horário e em setores com dois turnos, como Achados e Perdidos (7h–12h e 13h–21h30).
- O checklist não quebra quando o navegador bloqueia o armazenamento local.

## Construção

O protótipo é uma página única em HTML, CSS e JavaScript puro, em três camadas: dados, lógica e interface. Os 16 testes automatizados passam.

```mermaid
flowchart LR
  subgraph API["window.CEUMA"]
    D["js/data.js<br/>Setores, serviços, mapa"] --> L["js/logic.js<br/>Busca, status, 5º dia útil"]
  end
  A["js/app.js<br/>8 telas por rota (#/...)"] -- usa a API --> API
  T["tests/logic.test.js<br/>16 testes, node --test"] -- testa --> API
  H["index.html<br/>Carrega os 3 scripts em ordem"] -- carrega --> A
```

Dados e lógica formam a API `window.CEUMA`. A interface e os testes usam só essa API, o que permitiu construir FRONT e Lógica em paralelo.

### Arquivos

| Arquivo | Camada | Conteúdo |
| --- | --- | --- |
| `js/data.js` | Dados | 11 setores, serviços, mitos, glossário, checklist, pontos e rotas do mapa, feriados fixos. |
| `js/logic.js` | Lógica | `normalizar`, `buscar`, `getSetor`, `statusSetor`, `feriados`, `quintoDiaUtil`, `checklistEstado`, `marcarChecklist`, `progressoChecklist`. |
| `js/app.js` | Interface | Rotas e montagem das telas, usando só as funções de `window.CEUMA`. |
| `index.html`, `css/styles.css` | Interface | Estrutura e visual mobile-first com modo escuro. |
| `tests/logic.test.js` | Testes | 16 testes com `node --test`. |

### Telas

| Endereço | Tela |
| --- | --- |
| `#/inicio` | Boas-vindas, busca, atalhos dos serviços mais comuns, progresso da 1ª semana e mito do dia. |
| `#/buscar?q=` | Resultados da busca. |
| `#/setores` | Lista com filtro por categoria e por "aberto agora". |
| `#/setor/:id` | Ficha do setor com "como chegar" no mini-mapa. |
| `#/mapa` | Mapa ilustrativo completo. |
| `#/semana` | Checklist da 1ª semana. |
| `#/regras` | Mitos × verdades, calculadora do 5º dia útil e glossário. |
| `#/emergencia` | Pronto Atendimento e Segurança. |

### Regras de negócio na lógica

- **Feriados:** fixos nacionais mais os móveis calculados a partir da Páscoa: Carnaval (segunda e terça), Sexta-feira Santa e Corpus Christi.
- **5º dia útil:** pula sábados, domingos e feriados, e mostra quais dias foram ignorados e por quê.
- **Status do setor:** respeita turnos, feriados e o fim do atendimento presencial da Central de Matrícula a partir do dia 15. Quando o horário não está confirmado, mostra "horário a confirmar" em vez de fechado.

### Revisão e correções

A revisão final achou seis problemas, todos corrigidos antes da publicação.

| Problema encontrado | Correção |
| --- | --- |
| ProUni e FIES apontavam para o setor errado. | Inscrição vai para a Central de Matrícula; renovação e baixa parcial, para a CAA. |
| Renegociação de parcelas antigas mandava o aluno à CAA. | Passou a indicar a Cobrafix. |
| O status ignorava feriados e a regra do dia 15. | A função de status passou a considerá-los. |
| Horário da Biblioteca divergente. | Seg–sex 8h–21h30 com selo "a confirmar"; sábado 8h–12h30. |
| Setores sem horário confirmado sumiam do filtro "abertos" e da Emergência. | Passaram a aparecer com "horário a confirmar". |
| A ordem da busca favorecia resultados menos relevantes. | Ranking ajustado. |

## Entrega e hospedagem

O código está no repositório [marciowsz/prototipoManualdoSobrevivente](https://github.com/marciowsz/prototipoManualdoSobrevivente), commit `d775a94`, e o site está no ar pelo GitHub Pages.

- **Site:** [marciowsz.github.io/prototipoManualdoSobrevivente](https://marciowsz.github.io/prototipoManualdoSobrevivente/).
- **Publicação:** o GitHub Pages lê a branch `gh-pages`. A branch `main` guarda o mesmo código.
- **Para atualizar:** enviar as mudanças para `main` e `gh-pages`. Outra opção é trocar a fonte do Pages para `main` em Settings → Pages; aí basta enviar para `main`.
- **Para rodar localmente:** abrir o `index.html` ou rodar `python -m http.server 8765` na pasta do projeto.
- **Para testar:** `node --test`.

## Pendências, riscos e próximos passos

O maior risco é o aluno confiar em um dado ainda não validado. Por isso a prioridade é confirmar com os setores o que está marcado "a confirmar".

- [ ] Confirmar local, horário e contato da Coordenação, do NADD, da Segurança, do Pronto Atendimento e do Setor de Estágio.
- [ ] Confirmar o horário de segunda a sexta da Biblioteca e os dias de funcionamento do Achados e Perdidos.
- [ ] Obter o contato da Cobrafix.
- [ ] Validar a tabela de taxas com a CAA antes de mostrar valores.
- [ ] Trocar o mapa ilustrativo por uma planta real do campus.
- [ ] Testar com calouros de verdade e ajustar a busca pelas palavras que eles usam.
- [ ] Decidir se as transcrições das entrevistas em `docs/fontes/` devem continuar públicas no repositório. Elas têm nomes de pessoas entrevistadas e da equipe.
