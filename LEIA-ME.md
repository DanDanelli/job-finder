# Busca de vagas no Claude Cowork

O Claude procura vagas para você, dá uma nota de 0 a 100 para cada uma de acordo com o
seu perfil e aprende com o que você decide. Não precisa instalar nada nem saber
programar: é uma pasta com alguns arquivos e o app do Claude.

## Do que você precisa

- O app do Claude para computador (Mac ou Windows), com um plano pago que inclua o
  Cowork.
- Uma conta no Indeed (gratuita). Se não tiver, dá para criar durante o passo 2.
- O seu currículo em PDF.

## Passo a passo

### 1. Baixe a pasta

1. Clique neste link:
   [job-search-cowork.zip](https://github.com/DanDanelli/job-finder/releases/latest/download/job-search-cowork.zip).
   O download começa sozinho; você não precisa de conta no GitHub. O arquivo vai para
   a pasta **Downloads** (Transferências).
2. Descompacte o arquivo:
   - **Mac:** clique duas vezes no `job-search-cowork.zip`. Aparece, ao lado dele, uma
     pasta chamada `job-search`.
   - **Windows:** clique com o botão direito no `job-search-cowork.zip`, escolha
     **Extrair tudo...** e depois **Extrair**. Aparece uma pasta chamada `job-search`.
3. Mova a pasta `job-search` para a sua pasta **Documentos**. Se quiser, renomeie para
   `vagas`.

Se o link não baixar e você cair numa página do GitHub:

1. Na página do projeto
   ([github.com/DanDanelli/job-finder](https://github.com/DanDanelli/job-finder)), procure
   **Releases** na coluna da direita e clique na versão mais recente.
2. Desça até **Assets** e clique em **job-search-cowork.zip**.

Não use o botão verde **Code** > **Download ZIP**: ele baixa o projeto inteiro, com
programas que você não precisa, e não a pasta pronta.

Os seus dados vão ficar nessa pasta, no seu computador. Não compartilhe a pasta com
ninguém.

### 2. Conecte o Indeed

1. No app do Claude, abra **Customize** e depois **Connectors** (Conectores).
2. Clique no **+**, procure **Indeed** e clique em **Connect**.
3. Entre com a sua conta do Indeed.

O Indeed tem vagas de todas as áreas no Brasil. O Claude também procura em sites como
Gupy, vagas.com.br e InfoJobs pela busca na web, sem você precisar configurar nada.

### 3. Crie o projeto no Cowork

1. No app do Claude, abra o **Cowork** e crie um projeto novo.
2. Escolha **Use an existing folder** (usar uma pasta existente) e selecione a pasta do
   passo 1.

### 4. Crie o seu perfil

Numa conversa nova dentro do projeto, escreva **criar meu perfil** e anexe o seu
currículo (ou coloque o PDF dentro da pasta).

O Claude lê o currículo e pergunta o que faltar: onde você pode trabalhar, se aceita
remoto ou híbrido, CLT ou PJ, salário mínimo, o que você não quer. Leia o perfil que
ele escrever e peça as correções que quiser. Ele só grava quando você aprovar.

Quer saber o que vai em cada parte do perfil, ou prefere preencher você mesmo? Veja
"Os arquivos, um por um", no fim deste guia.

### 5. Busque vagas

Escreva **buscar vagas**. O Claude procura, dá as notas e mostra as melhores, cada uma
com um número (J1, J2...), um resumo, os pontos fortes, o que falta e o link.

Depois diga o que achou, do seu jeito:

- "salvar J3"
- "descartar J5, é agência de publicidade"
- "me candidatei à J7"

O motivo é o que mais ensina o Claude. Com o tempo, as notas ficam mais parecidas com
o seu gosto.

### 6. Toda semana

Escreva **revisão semanal** (uma vez por semana, por exemplo às segundas). O Claude:

- mostra onde a nota dele e a sua decisão não bateram;
- propõe até 3 regras novas a partir das suas decisões, e só usa as que você aprovar;
- limpa as vagas antigas, para a pasta não crescer sem parar.

Se quiser que isso aconteça sozinho, peça ao Claude no projeto para agendar uma tarefa:
por exemplo, "buscar vagas todo dia às 8h" e "revisão semanal toda segunda às 9h".

### 7. Painel no celular (opcional)

Escreva **criar meu painel**. O Claude cria uma página só sua, com as vagas em abas
(Novas, Salvas, Candidatei, Descartadas e encerradas), e manda o link. Abra o link no
celular ou no computador, entrando com a sua conta do Claude, e guarde nos favoritos.

Na página você salva, descarta ou marca que se candidatou com um toque, e pode escrever
o motivo. O Claude passa essas decisões para a pasta na próxima vez que você pedir
qualquer coisa a ele (ou na próxima tarefa agendada). Até lá, a vaga mostra
"aguardando o Claude" e dá para desfazer.

A página é privada: só você abre, a não ser que compartilhe o link.

## O que esperar

- **Ele não se candidata por você.** O Claude só procura e avalia; quem se candidata,
  manda mensagem ou entra em sites é você.
- **Ele pode errar.** Os filtros e as notas são julgamento do Claude, não uma regra
  fixa. Quase sempre acerta, mas confira a vaga antes de se candidatar.
- **O LinkedIn não abre para o Claude.** Vagas que só existem lá ganham uma nota
  baseada só no trecho da busca, e o Claude avisa quando isso acontece.
- **Cada busca gasta parte do limite do seu plano.** Se o limite acabar rápido, busque
  menos vezes por semana.

## Se algo der errado

- **O Claude não segue o passo a passo** (não grava as vagas, não usa os números J1,
  J2...): abra o arquivo `CLAUDE.md` da pasta, copie todo o texto e cole nas
  instruções do projeto (em **Customize**, no projeto do Cowork).
- **O Claude diz que não tem o Indeed:** confira se o conector está ligado na conversa
  (botão **+** na caixa de mensagem, depois **Connectors**).
- **Você quer mudar o perfil:** escreva "atualizar meu perfil" e diga o que mudou.

## Os arquivos, um por um

A pasta tem seis arquivos. Você não precisa abrir nenhum deles: o Claude preenche e
atualiza tudo conversando com você. Esta parte serve para quem quer entender o que
está lá, conferir o que o Claude escreveu ou ajustar alguma coisa à mão.

| Arquivo | O que é | Quem preenche |
|---|---|---|
| `profile.md` | O seu perfil: quem você é e que vaga procura | O Claude, com você (passo 4). Você pode editar |
| `jobs.md` | Todas as vagas avaliadas e o que você decidiu | O Claude, a cada busca e decisão |
| `rules.md` | O que o Claude aprendeu com as suas decisões | O Claude propõe, você aprova |
| `CLAUDE.md` | As instruções que o Claude segue | Ninguém: já vem pronto |
| `panel.html` | A página do painel (passo 7) | Ninguém: o Claude só publica |
| `LEIA-ME.md` e `README.md` | Este guia, em português e em inglês | Ninguém |

**Como abrir um arquivo `.md`:** são arquivos de texto simples. No Mac, clique com o
botão direito, **Abrir com** > **TextEdit**. No Windows, botão direito, **Abrir com** >
**Bloco de Notas**. Se editar, salve e feche antes de pedir algo ao Claude.

Os títulos e os nomes dos campos ficam em inglês, porque é assim que o Claude os
procura. Não traduza nem apague essas partes. O que vem depois dos dois-pontos você
escreve em português mesmo.

### `profile.md`: o seu perfil

É o arquivo mais importante. É dele que saem as buscas, os filtros e a nota de cada
vaga. Ele vem com um exemplo (uma pessoa de marketing) para mostrar o formato; o Claude
troca pelo seu no passo 4.

**O começo do arquivo** tem as configurações gerais:

| Campo | O que escrever | Exemplo |
|---|---|---|
| `Language` | O idioma em que o Claude fala com você | `pt-BR` |
| `Minimum score to show` | A nota mínima para uma vaga aparecer para você. Abaixe para ver mais vagas, suba para ver só as melhores | `70` |
| `Maximum job age` | Vagas publicadas há mais tempo que isso são ignoradas | `14 days` |
| `Panel` | O link do seu painel. Não escreva: o Claude põe esta linha no passo 7 | |

**`## About me`**, quem você é. Um resumo de duas ou três linhas da sua experiência e:

- `Roles I'm after`: os cargos que você procura, separados por vírgula. Use os nomes
  que aparecem nos anúncios (por exemplo `Gerente de Marketing, Brand Manager`).
- `Seniority`: o seu nível (júnior, pleno, sênior, gerente, diretor...).
- `Languages`: os idiomas que você fala e o seu nível em cada um.
- `Industries`: os setores em que já trabalhou ou quer trabalhar.

**`## Skills`**, o que você sabe fazer, do mais importante para o menos, cada um com
um peso de 1 a 5 entre parênteses. O peso diz quanto aquilo conta na nota: uma vaga que
pede as suas habilidades de peso 5 ganha mais pontos que uma que pede só as de peso 2.

```
- Gestão de campanhas (5)
- Pesquisa de mercado (4)
- Google Analytics (3)
```

**`## Hard filters`**, o que elimina uma vaga antes mesmo de ela ganhar nota. Use
só para o que é inegociável; o resto vai em Preferences.

| Linha | O que escrever |
|---|---|
| `Onsite or hybrid only in` | As cidades onde você aceita trabalho presencial ou híbrido |
| `Remote` | Para quem as vagas remotas precisam estar abertas (por exemplo, `open to people living in Brazil`) |
| `Work modes` | Os modelos que você aceita: `remote`, `hybrid`, `onsite` |
| `Contract types` | Os contratos que você aceita: `CLT`, `PJ`, `temporário`... |
| `Minimum salary` | O mínimo por tipo de contrato, por mês. Uma vaga só cai quando informa um salário claramente abaixo; sem salário informado, ela fica |
| `Blocked companies` | Empresas que você não quer ver, ou `(none)` |
| `Blocked words in the title` | Palavras que eliminam a vaga se estiverem no título (por exemplo `estágio, trainee`) |

**`## Preferences`**, o que pesa na nota. Escreva em frases curtas, do seu jeito:
"Prefiro empresas com marca própria", "Prefiro remoto". Atenção: o que você escrever
como "não quero" ("Não quero trabalhar em agência") vira impedimento e derruba a nota
para no máximo 40, então na prática a vaga some. Pode deixar vazio no começo; com o
tempo, a revisão semanal sugere regras.

**`## Searches`**, as buscas que o Claude faz, uma por linha: o termo e, depois do
`·`, os lugares.

```
- Gerente de Marketing · São Paulo, remote Brazil
- Analista de Marketing Sênior · São Paulo
```

Mais linhas encontram mais vagas, mas gastam mais do limite do seu plano. Comece com
3 a 5. A linha `We Work Remotely categories` só serve para vagas remotas no exterior;
se não for o seu caso, apague-a.

### `jobs.md`: as vagas

O Claude escreve aqui cada vaga que avaliou. O arquivo tem três partes:

- `## Recent`: as vagas com nota a partir do seu mínimo, com todos os detalhes.
- `## Below minimum`: as de nota baixa, uma linha cada, só para o Claude não
  avaliar de novo. Somem depois de 30 dias.
- `## History`: as vagas antigas já decididas, uma linha cada, guardadas por um ano
  para o Claude lembrar do seu gosto.

Uma vaga em `## Recent` fica assim:

```
### J42 · 78 · Gerente de Marketing, Empresa X
- seen 2026-11-23 · via Indeed · posted 2026-11-20
- São Paulo, hybrid · CLT · R$ 14.000/mês
- https://link-da-vaga
- Summary: por que combina ou não com você, em uma ou duas frases.
- Strengths: ...; ... · Gaps: ...; ... · Dealbreakers: none
- Decision: new
```

Na ordem: o número da vaga (J42), a nota (78), o cargo e a empresa; quando o Claude a
encontrou, onde e quando foi publicada; local, modelo de trabalho, contrato e salário;
o link; o resumo; os pontos fortes, o que falta e os impedimentos.

A última linha, `Decision`, é a sua decisão: `new` (ainda não decidiu), `saved`
(salvou), `applied` (se candidatou), `dismissed` (descartou) ou `closed` (o processo
acabou). É melhor decidir conversando com o Claude ("descartar J42, é agência") ou
pelo painel, porque ele grava a data e o motivo no formato certo. Se mudar à mão,
siga o mesmo formato: `Decision: dismissed 2026-11-24 · reason: é agência`.

### `rules.md`: o que o Claude aprendeu

Começa vazio. Na revisão semanal, o Claude olha os motivos das suas decisões e propõe
regras curtas, sempre com as vagas que as justificam:

```
## Proposed

- Descarta vagas em agências de publicidade. · 2026-11-30 · J12, J19 e J25 descartadas com o motivo "agência".
```

Ele pergunta sobre cada uma. A regra só passa a valer quando você aprova e ela vai
para `## Approved`; se você recusar, vai para `## Rejected` e ele não propõe de novo.
Você também pode escrever uma regra direto em `## Approved`, uma por linha.

### `CLAUDE.md`: as instruções

É o "programa" do projeto, escrito em inglês: onde procurar, como filtrar, como dar
nota, como guardar as decisões e como limpar o histórico. Não precisa mexer. Se o
Claude não estiver seguindo o passo a passo, veja "Se algo der errado", acima.

### `panel.html`: a página do painel

É a página que o Claude publica quando você pede **criar meu painel** (passo 7). Não
precisa abrir nem editar.
