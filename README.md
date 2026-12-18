# Clínica Despertar · página principal

A página inicial do site da Clínica Despertar (`despertaresi.com.br/`), em Next.js,
publicada como site estático na Turbo Cloud. Ela substitui a home do WordPress, que
continua no ar para o resto do site.

- **Conteúdo:** o pacote aprovado `pacote-wordpress-despertar-v2.zip`, anexo da tarefa
  [[Despertar] Subir as 3 páginas novas do site](https://app.clickup.com/t/17tkuw63mv7).
- **Ajustes de 12/2026:** a cliente pediu mudanças de texto e de estrutura (PDF "Ajustes no
  site" e áudios sobre o processo de atendimento). Foram aplicados direto em `conteudo/`,
  que passou a ser a fonte do texto: a equipe de acolhimento como primeiro contato,
  anamnese com os pais, nota fiscal mensal, pedido médico, frequência das sessões e
  WhatsApp. A comparação pixel a pixel abaixo vale para a versão anterior a eles.
- **Prévia aprovada:** [Principal](https://claude.ai/artifact/DFxizHUCcpNYUvfKUohzWc).
  A página gerada aqui foi comparada pixel a pixel com essa prévia, no celular (390 px)
  e no desktop (1280 px): sem diferença.
- **Padrão Genos:** começou do `template-lp/` de
  [genosgroup/padroes](https://github.com/genosgroup/padroes). Antes de mexer em medição,
  leia o `AGENTS.md`: esta é uma LP de **cliente**, e os IDs são os da Despertar.

Fono (`/fonoaudiologia-salvador/`) e TO (`/terapia-ocupacional-salvador/`) ficam em
repositórios próprios, com os mesmos componentes.

## Rodar

```bash
npm install
```

```bash
npm run dev
```

```bash
npm run build && npm run lint
```

`npm run build` gera o site inteiro em `out/`, pronto para publicar.

Em `npm run dev` o formulário não envia: quem recebe o lead é um arquivo PHP
(`public/api/lead/index.php`), e o `next dev` não roda PHP. Assim ninguém cria card de
teste no Kommo sem querer. Para testar o envio de ponta a ponta, depois do build:

```bash
LEAD_WEBHOOK_URL=https://seu-webhook-de-teste php -S 127.0.0.1:8080 -t out
```

## Onde está cada coisa

| Arquivo | O que é |
| --- | --- |
| `conteudo/pagina.html` e `conteudo/dsp-lp.css` | O HTML (que veio do `home.html` do pacote) e o CSS. Desde 12/2026 os ajustes da cliente são feitos aqui. O CSS é igual nas três páginas |
| `public/imagens/` | As 11 imagens do pacote que a home usa, com os nomes originais (as de fono e TO ficam nos repositórios delas) |
| `src/components/PaginaDoPacote.tsx` | Transforma o HTML do pacote na página e troca só o que dependia do WordPress |
| `src/components/Formulario.tsx` | O formulário "Primeira conversa", com a marcação da prévia aprovada |
| `src/components/BotaoFixo.tsx` | O botão fixo do celular, que some no topo e no formulário |
| `public/api/lead/index.php` | Recebe o lead, valida e repassa para o webhook do n8n. Igual nas três páginas |
| `public/api/lead/pagina.php` | O nome da página no Kommo ("Home") e o webhook desta página |
| `src/lib/site.ts` | O que muda de uma página da Despertar para outra: caminho, endereço, foto do topo |
| `src/lib/lead.ts` | Campos, opções e validação do formulário (a pergunta de idade muda por página) |
| `src/lib/medicao.ts` | **Todos os IDs de medição**, num lugar só. Vazio = desligado |
| `src/lib/conversao.ts` | Os eventos de Lead e Contato |
| `src/components/Tracking.tsx` | As tags (Google, Meta e Clarity), montadas no layout raiz |
| `src/app/page.tsx` | Title, description, Open Graph e os dados da clínica para a busca local |
| `src/app/sitemap.ts` e `public/robots.txt` | Do domínio inteiro, porque esta é a raiz |
| `src/app/globals.css` | O pouco que o tema do WordPress fazia, mais os estilos de erro do formulário |
| `hospedagem/` | Os scripts da publicação e o bloco do `.htaccess` da raiz (ver abaixo) |
| `.github/workflows/` | As automações de publicação e de teste de conexão |

### Pacote novo

Um pacote novo apaga os ajustes de 12/2026 que não estiverem nele. Compare antes de trocar.

1. Troque `conteudo/pagina.html` (o `home.html` do pacote) e `conteudo/dsp-lp.css` pelos
   novos e as imagens em `public/imagens/`.
2. Confira se os ids `dsp-form-slot`, `dsp-ok` e `dsp-fixo` continuam no HTML. É neles
   que o formulário e o botão fixo se encaixam.
3. `npm run build` e compare com a prévia nova.

## Publicação (Turbo Cloud)

A hospedagem é a **Turbo Cloud** (cPanel, CloudLinux e LiteSpeed), a mesma do WordPress
da Despertar. A página vai como **arquivos estáticos**, sem Node: o LiteSpeed serve os
arquivos direto, e o único pedaço dinâmico, o envio do lead, é um PHP pequeno.

**Como publicar:** em **Actions > Publicar na Turbo Cloud > Run workflow**. A automação
roda `npm run build` e envia o `out/` por FTPS com `hospedagem/publicar.sh`, que confere,
pelo tamanho, se cada arquivo chegou inteiro (o que não bater é reenviado uma vez; se
ainda não bater, a publicação para com erro). A ordem evita página quebrada durante a
troca: primeiro os arquivos novos (js, css, imagens), depois as páginas, e só no fim a
limpeza dos antigos. Ela **só roda
quando alguém dispara**, de propósito: publicar a home troca a home do WordPress, então
isso fica como decisão de alguém, não efeito colateral de um push. (Fono e TO publicam
sozinhas a cada push no `main`.)

**Convivência com o WordPress.** A home divide a raiz do site (`public_html`) com ele:

- só as pastas que são dela (`_next`, `imagens`, `api/lead`) são espelhadas, com os
  arquivos antigos apagados. Na raiz, os arquivos dela são enviados por cima, **sem
  apagar nada**;
- **trava de segurança:** se alguma dessas pastas já existir sem ter sido criada por esta
  publicação, nada é enviado;
- o `.htaccess` da raiz, que é do WordPress, só ganha o bloco de
  `hospedagem/htaccess-raiz.conf`, no topo, entre as marcas
  `# BEGIN/END Despertar LP principal`. É ele que faz o `/` abrir a home nova
  (`DirectoryIndex index.html index.php`). O resto do arquivo não é tocado, a versão anterior
  fica na raiz como `.htaccess.despertar-backup-<data>` (nome começado por `.ht`, que o
  servidor não entrega pela web; ficam as 10 mais recentes, e só quando o arquivo muda) e
  o bloco só é aplicado depois de todos os arquivos estarem no lugar;
- todo endereço que não é arquivo nem pasta desta página continua indo para o WordPress:
  /lp1, as páginas antigas, o painel.

Os redirecionamentos que descontinuam a /lp1 estão nesse mesmo bloco, em
`hospedagem/htaccess-raiz.conf`, desde 12/2026, e vão ao ar com a publicação da home:

| De | Para |
| --- | --- |
| /lp1 com `utm_content=200634454234` (FONO) ou `197778577821` (FONOAUDIOLOGIA), ou escrito `fono`/`fonoaudiologia` | /fonoaudiologia-salvador/ (301) |
| /lp1 com `utm_content=203827881070` (T.O), ou escrito `to`/`t.o`/`terapia-ocupacional` | /terapia-ocupacional-salvador/ (301) |
| /lp1 sem esses utm_content, com `utm_term` que tem "fono" / "ocupacional" | fono / TO (301) |
| /lp1 com qualquer outra coisa (link sem UTM, Instagram, impresso) | / (301) |
| /primeira-visita (QR code) | /fonoaudiologia-salvador/ (302) |

A query string vai junto (UTMs, gclid). Os anúncios mandam no `utm_content` o ID da tabela:
é o que veio em 100% dos leads pagos da /lp1 no Kommo. O nome escrito e a palavra-chave são
reserva, para link montado à mão e anúncio com ID novo. Testado num Apache local com o
`.htaccess` do WordPress embaixo, antes de publicar.

**Segredos** (em **Settings > Secrets and variables > Actions**, iguais nos três
repositórios da Despertar):

| Segredo | O que é |
| --- | --- |
| `DESPERTAR_SSH_HOST` | O servidor (`br.brasil105-9070.com.br`). O nome ficou do plano com SSH; se preferir, crie `DESPERTAR_FTP_HOST`, que tem prioridade |
| `DESPERTAR_FTP_USER` | O usuário da conta FTP criada no cPanel (Contas FTP), com a pasta `public_html` como raiz |
| `DESPERTAR_FTP_PASSWORD` | A senha dessa conta FTP |

Porta diferente de 21? Crie a variável `DESPERTAR_FTP_PORT`.

**Por que FTPS e não SSH.** O firewall da Turbo Cloud não deixa as máquinas do GitHub
entrarem por SSH (a porta não responde), e a 21 responde. A conexão é sempre
criptografada (FTP com TLS, com o certificado do servidor conferido): se o servidor não
aceitar TLS, nada é enviado. A conta FTP só enxerga a `public_html`, então a publicação
não alcança o `.despertar-lp.php`, que fica fora dela.

**Testar a conexão:** **Actions > Testar conexão com a Turbo Cloud > Run workflow**
entra por FTPS, confere o certificado, a raiz do site, o que já existe nela e se dá para
gravar (com um arquivo de teste apagado na hora), e não publica nada. O log mostra só sim/não, sem listar arquivos, porque o log de um
repositório público é público.

O caminho inteiro (FTPS com TLS obrigatório, conferência dos arquivos, `.htaccess`,
convivência com um WordPress, envio do lead pelo PHP) foi testado num servidor local
montado como o da Turbo Cloud (Pure-FTPd, o FTP padrão do cPanel) antes da primeira
publicação.

## Medição

| Momento | Google Ads (`AW-16923338982`) | Meta (Pixel `984879360375130`) | GA4 |
| --- | --- | --- | --- |
| Carregou a página | (tag carregada) | `PageView` | desligado |
| Lead enviado **com sucesso** | conversão `…/1OExCPnL-qsaEObR1oU_` | `Lead` | `generate_lead` (quando ligar) |
| Clique no WhatsApp da confirmação | conversão `…/pPSJCJrC4qsaEObR1oU_` | `Contact` | `whatsapp_clicado` (quando ligar) |

Mais o Microsoft Clarity (`qy00gm1j1s`), que já estava no site antigo.

O que muda em relação ao site antigo, que media tudo pelo `GTM-MDXF8NKB`:

- **Lead na Meta passa a existir.** No GTM antigo o Pixel só recebia PageView e Contact.
- **A conversão de lead do Google Ads só conta envio com sucesso.** No GTM ela disparava
  em qualquer envio de formulário, até nos que falhavam.
- **A conversão do Google Ads que disparava em toda visualização de página
  (`-BduCL3e-6saEObR1oU_`) não foi trazida.** Visita não é conversão.
- **Sem GTM.** As tags estão no código, versionadas (padrão §1.6 e §4.1).

Todos os disparos ficam em `try/catch`: com bloqueador de anúncio o formulário envia
igual. Isso foi testado.

## Formulário e envio do lead

Campos: nome, WhatsApp, "Para quem é o atendimento?" (obrigatório) e "Alguém indicou a
Despertar?" (obrigatório só na home, desde 12/2026: é o que mostra o encaminhamento por
escola e pediatra. Na fono e na TO é opcional, a pedido da cliente; quem decide é
`QUEM_INDICOU_OBRIGATORIA` em `src/lib/lead.ts`. O PHP não exige em nenhuma, para página
antiga aberta no navegador não perder lead). As opções são as do LEIA-ME do pacote. Junto vão a origem da
visita (utm_source, utm_medium, utm_campaign, utm_content, utm_term, gclid, gbraid, wbraid
e fbclid), o referrer e a URL de chegada (`src/lib/rastreio.ts`, igual nas três páginas).

- **Clique de anúncio** (chegada com qualquer um desses parâmetros) fica guardado no
  `localStorage` por **90 dias**, a janela de clique do Google Ads. Quem clica no anúncio de
  fono e volta dias depois pela home, sem a query string, chega no Kommo com o gclid e as
  UTMs do clique. Vale o último clique com parâmetro (o mesmo critério do n8n).
- **Chegada orgânica** fica só na sessão: a primeira página da visita vale até o envio.
- Se o clique foi em outra visita (mais de 30 min antes do envio), vai também
  `data_do_clique` (Brasília, `2026-12-05T21:04:10-03:00`). No mesmo acesso não vai, porque o
  n8n grava em "Data do clique" a hora do envio. Hoje o n8n põe esse campo na nota do card;
  para gravar em "Data do clique", o fluxo precisa ler `data_do_clique` (no nó "Ler
  formulário", pô-lo entre os técnicos, e no "Decidir e montar" usar ele no lugar de `d.ts`).
  **Não renomeie o campo "Data do clique" no Kommo:** o n8n acha os campos pelo nome, e o
  campo pararia de ser preenchido.
- gbraid e wbraid são o que o Google manda no lugar do gclid em parte dos cliques de
  iPhone. O n8n grava o primeiro que vier no campo gclid.

O formulário manda o lead para `/api/lead/` (o `public/api/lead/index.php`), que valida e
repassa para uma **automação no n8n**, que cria o card no Kommo. O webhook desta página
é `https://webhook.automacaogenosgroup.com.br/webhook/despertar-lp-principal`, em
`public/api/lead/pagina.php`. Fono e TO têm o seu, terminando em `despertar-lp-fono` e
`despertar-lp-to`. O JSON:

```json
{
  "pagina": "Home",
  "nome": "Maria",
  "whatsapp": "5571999990000",
  "idade": "Criança de 2 a 4",
  "quem_indicou": "Pediatra ou neuropediatra",
  "utm_source": "google",
  "utm_medium": "cpc",
  "utm_campaign": "...",
  "utm_content": "200634454234",
  "utm_term": "...",
  "gclid": "...",
  "gbraid": "",
  "wbraid": "",
  "fbclid": "",
  "referrer": "",
  "pagina_de_entrada": "https://despertaresi.com.br/?utm_source=google&...",
  "enviado_em": "2026-11-08T20:30:15Z"
}
```

- `pagina` é a nota do card no Kommo ("Home"; em fono é "LP Fono" e em TO, "LP TO").
- `idade` vai para o campo **"Idade da criança"** do Kommo, o mesmo nas três páginas,
  como diz a tarefa. Aqui a pergunta é "Para quem é o atendimento?", porque a principal
  também atende adulto e idoso. O campo foi criado no Kommo em 10/11.
- Todo contato de paciente passa pelo formulário, porque o WhatsApp não leva UTM para o
  Kommo. Não há botão de WhatsApp para paciente, nem na confirmação depois do envio: o card
  já foi criado, e um segundo contato pelo WhatsApp duplicaria o lead. O WhatsApp só
  aparece se o envio falhar (para o lead não se perder) e na área para profissionais.
- O JSON é o mesmo nas três páginas, então a automação trata as três do mesmo jeito.
- O WhatsApp já vai com o 55 na frente.
- Os nomes das UTMs, do gclid e do fbclid são os dos campos de rastreio que já existem no
  Kommo da Despertar. "Quem indicou?" também já existe.

**Se o envio falhar, o formulário não finge que enviou.** O PHP responde erro, a página
mostra "Não conseguimos enviar agora" com o link do WhatsApp, e nenhuma conversão é
contada.

**Proteção do webhook.** O endereço está escrito no código, e este repositório é
público: quem o encontrar consegue mandar lead falso para o n8n e, de lá, para o Kommo.
Para fechar isso:

1. ligue a autenticação por cabeçalho (Header Auth) no nó de webhook do n8n, com
   `Authorization` e o valor `Bearer <senha>`;
2. no cPanel, crie o arquivo `.despertar-lp.php` na pasta do usuário, **fora** da
   `public_html` (Gerenciador de Arquivos), com:

   ```php
   <?php
   return ['token' => '<senha>'];
   ```

O PHP manda o cabeçalho sempre que esse arquivo existe. A senha não vai para o GitHub
nem fica acessível pela web, e vale para as três páginas.

## Antes de ir ao ar

- [ ] **GA4:** criar a propriedade da Despertar e preencher `GA_ID` em `src/lib/medicao.ts`.
- [x] **Automação do n8n:** os três webhooks (`despertar-lp-principal`, `-fono`, `-to`)
      estão no fluxo "[Rastreamento] Rastreamento Google | LP | Kommo", com uma linha cada
      na Data Table `[Kommo] Formulários`. Testado em 10/11 nas três páginas, com e sem UTM.
      No Kommo, "Idade da criança" foi criado e "Quem indicou?" já existia.
- [ ] **Proteger o webhook** (ver acima): primeiro o `.despertar-lp.php` no cPanel, depois
      o Header Auth nos três nós do n8n. Na ordem inversa, os leads falham no meio.
- [x] **Home publicada** em 10/11, com fono e TO já no ar (o sitemap lista as três).
- [ ] **Parte 4 do [checklist](https://github.com/genosgroup/padroes/blob/main/checklist-lp.md):**
      lead de teste real pelo celular (card no Kommo com nota, origem e os campos novos),
      conversão no Google Ads, Lead no Meta Pixel Helper, PageSpeed no celular.
- [ ] **Google Ads:** conferir se a conversão de visualização de página
      (`-BduCL3e-6saEObR1oU_`) está como principal. Se estiver, as campanhas otimizam
      para visita, e a troca para esta página vai mudar o lance.
- [ ] **Inventário:** registrar a página na planilha
      [UTMs e páginas](https://docs.google.com/spreadsheets/d/16Imi0K-b4Vb7sijtPDagR8-5IAbJ4YQ8177BRfNpAzc/edit),
      com o link da bio do Instagram (`utm_source=instagram&utm_medium=social&utm_campaign=bio`).
- [ ] **PHP do site:** o WordPress roda em PHP 7.4, sem atualização de segurança desde
      2022. O PHP do lead é compatível com ele, mas vale subir a versão.

## A equipe

Os cards ficam em `conteudo/pagina.html`, na seção `#equipe` (na home, um acordeão por
especialidade, com a contagem "N profissionais" no `<small>` de cada uma). A lista atual
veio do documento "LISTA - PROFISSIONAIS + FOTO" da clínica, em 12/2026. Para incluir
ou trocar alguém:

1. Foto em `public/imagens/dsp-lp-equipe-nome.webp`, em WebP, retrato 4:5 (420×525), com
   o rosto inteiro e respiro: a cliente não quer recorte apertado.
2. Copie um `<article class="dsp-lp-membro">` e troque foto, `alt`, `width`/`height`,
   nome, cargo e registro. Sem registro, apague o `<p class="dsp-lp-membro__registro">`.
   O caminho do WordPress no `src` é trocado sozinho pelo de `public/imagens/`.
3. Registro no padrão do conselho: `CRFa 4.00000`, `CRP 03/00000`, `CREFITO-7/00000-TO`
   (ou `-F` na fisioterapia), com a barra antes do número.
4. Cada página mostra só a especialidade dela: na de fono, só fonos; na de TO, só TOs; na
   home, todos, cada um na equipe da sua especialidade. A Mayara (diretora clínica) vem
   sempre em primeiro onde aparece. Quem aparece em mais de uma página muda em todas.
5. Só nome, foto, cargo e registro vão para o site. A lista da clínica traz aniversário,
   telefone e e-mail: isso não entra.
