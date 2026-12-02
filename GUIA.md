# 📘 Guia de Gestão — Site e Email do Rotary Club da Guarda

> **Para quem é este guia?** Para quem gere (ou vai passar a gerir) o site `rotaryclubguarda.org` e o email `contacto@rotaryclubguarda.org`.
> Não é preciso ser da área de informática: cada tarefa está explicada passo a passo.
>
> **Última revisão:** dezembro de 2026

---

## Índice

1. [O essencial em 1 minuto](#1-o-essencial-em-1-minuto)
2. [As peças e onde vivem](#2-as-peças-e-onde-vivem)
3. [Pequeno glossário](#3-pequeno-glossário)
4. [Rotinas: o que fazer e quando](#4-rotinas-o-que-fazer-e-quando)
5. [Tarefas passo a passo](#5-tarefas-passo-a-passo)
6. [Quando algo corre mal](#6-quando-algo-corre-mal)
7. [Passagem de testemunho](#7-passagem-de-testemunho)
8. [O que aprendemos em 2026](#8-o-que-aprendemos-em-2026)

---

## 1. O essencial em 1 minuto

O clube tem **três coisas** a funcionar na internet. Todas dependem de uma quarta: **o domínio**.

```
                    ┌─────────────────────────────────┐
                    │  DOMÍNIO  rotaryclubguarda.org   │  ← o "nome" do clube na internet
                    │  (alugado à Namecheap, por ano)  │     Se não for renovado, TUDO pára.
                    └───────────────┬─────────────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             ▼                      ▼                      ▼
     ┌───────────────┐     ┌────────────────┐     ┌──────────────────┐
     │     SITE      │     │     EMAIL      │     │   FORMULÁRIO DE  │
     │  (na Amazon   │     │ contacto@...   │     │     CONTACTO     │
     │   AWS)        │     │ (no Zoho Mail) │     │  (na Amazon AWS) │
     └───────────────┘     └────────────────┘     └──────────────────┘
```

**As três regras de ouro:**

1. 🔁 **O domínio renova-se todos os anos** (próxima renovação: **dezembro de 2027**). A renovação é automática, mas o cartão de pagamento tem de estar válido.
2. 📬 **O email do clube só é lido entrando no Zoho Mail.** Não é reencaminhado para lado nenhum (o plano gratuito não o permite). Se ninguém entrar, ninguém lê.
3. 🗓️ **Uma vez por mês**, fazer a verificação da [secção 4](#4-rotinas-o-que-fazer-e-quando) (5 minutos).

### ℹ️ Informação do clube (a manter atualizada no site)

| | |
|---|---|
| **Reuniões** | Segundas-feiras, às 21h30 |
| **Local** | Hotel Versatile — Av. Monsenhor Mendes do Carmo, 6300-586 Guarda |
| **Email** | contacto@rotaryclubguarda.org |

> Sempre que esta informação mudar, atualizar também o site (rodapé de todas as páginas e página de Contactos) — ver [5.3](#53-alterar-e-publicar-o-site-gestor).

---

## 2. As peças e onde vivem

| Peça | Para que serve | Onde vive | Quem paga / custo |
|---|---|---|---|
| **Domínio** `rotaryclubguarda.org` | O nome do clube na internet | **Namecheap** (namecheap.com) | Gestor · ~15–20 USD/ano |
| **Site** | As páginas que os visitantes veem | **Amazon AWS** (S3 + CloudFront) | Gestor · ~1–2 USD/mês (inclui todos os serviços AWS) |
| **"Lista telefónica" do domínio** (DNS) | Diz à internet onde está o site e onde entregar o email | **Amazon AWS** (Route 53) | incluído acima |
| **Email** `contacto@rotaryclubguarda.org` | Email oficial do clube | **Zoho Mail** (mail.zoho.eu) — plano gratuito | Grátis |
| **Formulário de contacto** | Mensagens enviadas pelo site | **Amazon AWS** (API Gateway + Lambda + DynamoDB + SNS) | incluído acima |
| **Código do site** | Os ficheiros das páginas (texto, imagens) | **GitHub** — repositório `aws-serverless-rotary` (público) | Grátis |

### Como chega um visitante ao site

```
Visitante escreve rotaryclubguarda.org
   │
   ▼
Namecheap diz: "a lista telefónica deste domínio está na AWS (Route 53)"
   │
   ▼
Route 53 diz: "o site está no CloudFront"
   │
   ▼
CloudFront entrega as páginas guardadas no S3  ──►  página aparece no ecrã
```

### Como chega um email ao clube

```
Alguém envia email para contacto@rotaryclubguarda.org
   │
   ▼
Route 53 diz: "o email deste domínio é entregue ao Zoho"
   │
   ▼
Fica na Caixa de entrada do Zoho Mail  ──►  só é lido quando alguém entra em mail.zoho.eu
```

### Como chega uma mensagem do formulário de contacto

```
Visitante preenche o formulário no site
   │
   ▼
API Gateway → Lambda (pequeno programa)
   ├──► guarda a mensagem numa base de dados (DynamoDB)
   └──► envia um aviso por email (SNS) para o email pessoal do gestor
```

> ⚠️ As mensagens do formulário **não** vão para `contacto@`. Vão para o email pessoal configurado pelo gestor. Ao mudar de gestor, isto tem de ser alterado (ver [secção 7](#7-passagem-de-testemunho)).

---

## 3. Pequeno glossário

| Termo | Em linguagem simples |
|---|---|
| **Domínio** | O "nome" na internet (`rotaryclubguarda.org`). É alugado, nunca comprado: renova-se todos os anos. |
| **Registrar** | A empresa a quem se aluga o domínio. No nosso caso, a **Namecheap**. |
| **DNS** | A "lista telefónica" da internet: traduz o nome do domínio para os sítios onde estão o site e o email. |
| **Nameservers** | Indicação, guardada na Namecheap, de *onde* está a lista telefónica (no nosso caso, na AWS). |
| **AWS** | Amazon Web Services: a "nuvem" da Amazon onde o site está alojado. |
| **S3** | O "armário" da AWS onde estão guardados os ficheiros do site. |
| **CloudFront** | O serviço que entrega o site rapidamente aos visitantes. Guarda cópias — por isso, após uma alteração, é preciso "limpar a cache" (*invalidação*). |
| **Repositório / GitHub** | Onde está guardado o código do site, com o histórico de todas as alterações. |
| **Commit / push** | Gravar uma alteração no repositório / enviá-la para o GitHub. |
| **Terminal / linha de comandos** | Janela onde se escrevem comandos de texto. Usada para publicar o site. |

---

## 4. Rotinas: o que fazer e quando

### 🗓️ Todos os meses (primeira segunda-feira, ~5 minutos)

- [ ] Entrar em **mail.zoho.eu** com `contacto@rotaryclubguarda.org`
  - Ler a **Caixa de entrada**
  - Ler também a pasta **Notification** ← é aqui que o Zoho avisa se o domínio vai expirar
- [ ] Abrir **https://rotaryclubguarda.org** e confirmar que o site aparece
- [ ] No email pessoal do gestor, procurar mensagens da **Namecheap** e da **AWS** (avisos de renovação, pagamentos, faturas)

### 📅 Todos os anos

| Quando | O quê |
|---|---|
| **1 mês antes** da renovação (novembro) | Namecheap → confirmar que o **Auto-Renew** está ligado e que o **cartão** é válido |
| **No dia seguinte** à renovação (dezembro) | Confirmar que a renovação aconteceu (ver [5.4](#54-verificar-e-renovar-o-domínio)) |
| Janeiro | Atualizar o ano no rodapé do site ("© 2027 …") |

---

## 5. Tarefas passo a passo

### 5.1 Ler e responder ao email do clube

1. Abrir **https://mail.zoho.eu** (⚠️ `.eu`, não `.com` — o email do clube está no centro de dados europeu do Zoho).
2. Entrar com **`contacto@rotaryclubguarda.org`** e a respetiva password.
3. Ler, responder e arquivar como em qualquer email.

💡 **Dica:** instalar a aplicação **Zoho Mail** no telemóvel e ativar as notificações. Assim não é preciso lembrar-se de entrar.

### 5.2 Pedir uma alteração ao conteúdo do site

Qualquer membro pode propor alterações (textos, fotos, eventos, notícias). Basta enviar ao gestor:

- **Que página** (ex.: "Eventos", "Notícias")
- **O que mudar** (texto novo, texto a retirar)
- **Imagens**, se houver (em anexo, de preferência JPG, com boa qualidade)

### 5.3 Alterar e publicar o site (gestor)

O processo tem duas partes: **editar** os ficheiros e **publicar**.

```
 1. Editar          2. Gravar no GitHub        3. Publicar                  4. Confirmar
 ──────────         ───────────────────        ──────────                   ───────────
 ficheiros da   ──► commit + push       ──►   s3 sync  +  invalidação  ──► ver o site
 pasta frontend/                              (no computador do gestor)
```

**Parte A — Editar** (pode ser feito com ajuda de um assistente de IA, como o Claude, que edita os ficheiros e faz o commit, sempre com aprovação do gestor)

- Os ficheiros das páginas estão na pasta `frontend/` do repositório:

| Página no site | Ficheiro |
|---|---|
| Início | `frontend/index.html` |
| Sobre Nós | `frontend/sobre-nos.html` |
| Destaques | `frontend/projetos.html` |
| Eventos | `frontend/eventos.html` |
| Notícias | `frontend/noticias.html` |
| Junte-se a Nós | `frontend/junte-se.html` |
| Distrito 1970 | `frontend/distrito1970.html` |
| Contactos | `frontend/contato.html` |
| Imagens | `frontend/imagens/` |
| Aspeto (cores, letras) | `frontend/css/style.css` |
| Formulário (⚠️ não mexer sem saber) | `frontend/js/script.js` |

**Parte B — Publicar** (no terminal do computador do gestor, com o AWS CLI configurado — ver [secção 7](#7-passagem-de-testemunho))

```bash
# 1. Entrar na pasta do repositório e trazer as últimas alterações
cd ~/caminho/para/aws-serverless-rotary
git pull

# 2. SIMULAR primeiro (não altera nada) — ler a lista com atenção
aws s3 sync frontend/ s3://rotary-club-guarda-site --profile <perfil> --dryrun

# 3. Publicar de verdade
aws s3 sync frontend/ s3://rotary-club-guarda-site --profile <perfil>

# 4. Limpar a cache do CloudFront (para os visitantes verem já a versão nova)
aws cloudfront create-invalidation --distribution-id ED43KH06SYLLC --paths "/*" --profile <perfil>
```

> **Como ler a simulação (passo 2):**
> - ✅ Devem aparecer só os ficheiros que alterou, marcados `(dryrun) upload`.
> - ⚠️ Se aparecer **`delete`**, **pare** — algo seria apagado do site.
> - ⚠️ Se aparecer `js/script.js` sem o ter alterado, **pare e compare** (é o ficheiro que liga o formulário de contacto).
> - ℹ️ Numa pasta acabada de descarregar (*clone* novo), aparecem **todos** os ficheiros: é normal, porque as datas são todas de hoje.

**Parte C — Confirmar:** esperar 1–2 minutos e abrir o site. Se ainda aparecer a versão antiga, forçar a atualização no browser (`Ctrl + Shift + R`).

### 5.4 Verificar e renovar o domínio

**Verificar a data de expiração** (qualquer computador com terminal):

```bash
whois rotaryclubguarda.org | grep -i 'Expiry Date'
```

**Ou pela Namecheap:** namecheap.com → *Sign In* → **Domain List** → `rotaryclubguarda.org`.

No ecrã do domínio, confirmar:

| Campo | Deve estar |
|---|---|
| Status | **ACTIVE** |
| Auto-Renew | **Ligado** (verde) |
| Nameservers | **Custom DNS** com 4 endereços `awsdns` (ver abaixo) |

Nameservers corretos (não alterar):
```
ns-798.awsdns-35.net
ns-348.awsdns-43.com
ns-1026.awsdns-00.org
ns-1617.awsdns-10.co.uk
```

**Para renovar manualmente** (se o automático falhar): Domain List → `rotaryclubguarda.org` → **Add Years** → pagar.

---

## 6. Quando algo corre mal

| Sintoma | Causa mais provável | O que fazer |
|---|---|---|
| O site **não abre** em lado nenhum ("não foi possível encontrar o servidor") **e** o email deixa de receber | **Domínio expirado** | Ver [5.4](#54-verificar-e-renovar-o-domínio). Se o `whois` disser "Domain not found", o domínio foi apagado e tem de ser **registado de novo** na Namecheap (com urgência — outra pessoa pode registá-lo). Depois, repor os 4 nameservers da secção 5.4. |
| O site abre, mas com **conteúdo antigo** depois de publicar | Cache do CloudFront | Repetir o comando de invalidação ([5.3](#53-alterar-e-publicar-o-site-gestor), passo 4) e esperar 2 minutos. |
| O site abre, mas o **email não recebe** | Problema no Zoho | Entrar em mail.zoho.eu e ver avisos; ver a pasta Notification. |
| O **formulário de contacto** dá erro | Ligação ao API Gateway / Lambda | Confirmar que `js/script.js` não foi alterado por engano. Se persistir, pedir ajuda técnica (ver infraestrutura no `README.md`). |
| A **fatura da AWS** sobe muito | Uso anormal | Existe um alarme que avisa por email acima de 5 USD/mês. Contactar alguém com conhecimentos técnicos. |

---

## 7. Passagem de testemunho

> ⚠️ **Situação atual (dez/2026):** a infraestrutura do site está numa **conta AWS pessoal do gestor atual**, e o domínio numa **conta Namecheap pessoal**. Para entregar a gestão a outra pessoa **não basta este guia** — é preciso transferir o acesso ou migrar as peças para contas do clube.

### Contas envolvidas (o novo gestor precisa de acesso a todas)

| Conta | O que dá acesso | Como transferir |
|---|---|---|
| **Zoho Mail** (`contacto@rotaryclubguarda.org`) | Email do clube | Entregar a password (e alterá-la em seguida). É uma conta do clube, não pessoal. |
| **Namecheap** | Domínio | Opção simples: *Push* do domínio para a conta Namecheap do novo gestor (gratuito, interno à Namecheap). |
| **AWS** | Site, DNS, formulário | Hoje é conta pessoal. Opções: (a) criar uma **conta AWS do clube** e migrar (o código Terraform no repositório recria tudo); (b) dar ao novo gestor um utilizador com permissões limitadas na conta atual (solução temporária). |
| **GitHub** | Código do site | Adicionar o novo gestor como colaborador do repositório, ou transferir o repositório. |

### Checklist de entrega

- [ ] Novo gestor tem acesso ao **Zoho Mail** e alterou a password
- [ ] Domínio transferido (*Push*) para a Namecheap do novo gestor, com **Auto-Renew** e **cartão válido**
- [ ] Acesso à **AWS** resolvido (migração ou utilizador próprio)
- [ ] Novo gestor tem o **AWS CLI** configurado e fez uma publicação de teste ([5.3](#53-alterar-e-publicar-o-site-gestor))
- [ ] **Avisos do formulário** (SNS) passaram a ir para o email do novo gestor
- [ ] **Alarme de custos** da AWS passou a avisar o novo gestor
- [ ] Novo gestor criou os **lembretes** da [secção 4](#4-rotinas-o-que-fazer-e-quando) no seu calendário
- [ ] Este guia foi revisto e a data de "Última revisão" atualizada

---

## 8. O que aprendemos em 2026

Entre **julho e dezembro de 2026**, o site e o email do clube estiveram **fora do ar** durante cerca de 5 meses.

| | |
|---|---|
| **O que aconteceu** | O domínio expirou a 30/06/2026 e não foi renovado (renovação automática desligada). Acabou por ser apagado e teve de ser registado de novo em 02/12/2026. |
| **Avisos que existiram** | A Namecheap enviou 4 avisos (30, 15, 7 dias e 24 h antes) para o email pessoal do gestor; o Zoho enviou mais 3 para a pasta *Notification* do email do clube. Nenhum foi lido a tempo. |
| **Consequência** | Emails enviados ao clube nesse período **não foram entregues**. |
| **O que mudou** | Renovação automática ligada; verificação mensal com lembretes no calendário; este guia. |

**A lição:** o site em si nunca avariou — o que falhou foi **ninguém estar a olhar para os avisos**. Por isso, a rotina mensal da secção 4 é a parte mais importante deste guia.
