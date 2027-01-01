<div align="center">

<img src="docs/img/capa.jpg" alt="Crachá: o RH da sua rede de lojas, fora da planilha" width="100%">

A ficha de cada colaborador, os prazos que a CLT cobra, a escala da semana, o
vale-transporte do mês e a folha da contabilidade, tudo num painel só. O RH
fica sabendo do que vai vencer antes de vencer.

[![Backend](https://img.shields.io/badge/backend-Django%20%2B%20DRF-092E20?style=flat-square&logo=django)](https://github.com/znt10/Cracha-back)
[![Frontend](https://img.shields.io/badge/frontend-Next.js%2016-000000?style=flat-square&logo=nextdotjs)](https://github.com/znt10/Cracha-front)
[![Planilha](https://img.shields.io/badge/importa-planilha%20do%20RH-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](#importar-sem-recomeçar)
[![Folha](https://img.shields.io/badge/folha-PDF%20da%20contabilidade-B30B00?style=flat-square)](#folha-de-pagamento)
[![License](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](#licença)

[Ver funcionando](#veja-funcionando) &middot;
[Novidades](#novidades) &middot;
[Backend](https://github.com/znt10/Cracha-back) &middot;
[Frontend](https://github.com/znt10/Cracha-front) &middot;
[Quick start](#quick-start)

</div>

---

## Veja funcionando

<table>
  <tr>
    <td align="center" width="30%"><b>🕐 A pessoa registra na loja</b></td>
    <td align="center"><b>🖥️ O RH acompanha no painel</b></td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/img/registro-na-loja.gif" alt="No celular da loja: ativar com o código, escolher o nome, digitar o PIN, tirar a selfie e ver a entrada registrada" width="100%"></td>
    <td valign="top"><img src="docs/img/painel-do-rh.gif" alt="O painel do RH: início com o que vence, registros do dia, colaboradores, férias, escala, vale-transporte, extras e ASO" width="100%"></td>
  </tr>
  <tr>
    <td valign="top"><sub>Código de ativação uma vez só → nome → PIN → selfie no contorno do rosto → entrada registrada com a hora.</sub></td>
    <td valign="top"><sub>Login → quem chegou e o que vence → entrada/saída do dia → colaboradores → férias → escala → VT → extras → ASO.</sub></td>
  </tr>
</table>

> As telas usam dados de demonstração de uma empresa fictícia
> ("Salgaderia Primavera"). A selfie do vídeo é uma câmera simulada com um
> rosto ilustrado.

---

## Novidades

O que entrou por último (dezembro de 2026):

| Quando | O que mudou |
|---|---|
| 18/12 | **Painel mais simples** — menu com os grupos *Mais* e *Configurações* recolhíveis, Início com o que pede atenção primeiro e a configuração do ponto em tela própria |
| 18/12 | **Telas do *Mais* com o mesmo jeito** de pesquisar, filtrar e ordenar (Férias com filtro em botões e ordem pela coluna) |
| 18/12 | **Registros**: quem registrou em cima, *Não chegou ainda* embaixo, com a foto ampliando ao tocar |
| 18/12 | **Correções automáticas do ponto** — entrada esquecida ontem não vira intervalo hoje; registro repetido logo depois da entrada é cancelado; extra só depois da saída normal |
| 18/12 | **Endereço da loja** — o CEP preenche a rua, o ponto do celular vira endereço, e o que o mapa não acha é salvo com aviso |
| 17/12 | **Extras na estação** — quem pode fazer extra, limites do extra nas Regras, almoço só pelo tempo |
| 17/12 | **Tolerância da saída**, separada da entrada, e o botão de **instalar o app** também na estação |
| 16/12 | **Hora fixa de entrada** com tolerância (até só para uma faixa de horário, como quem abre a loja) e a aba **Horas da semana** |
| 16/12 | **Horário diferente por pessoa** — com ou sem intervalo, com data para acabar, e a meta da semana calculada |
| 16/12 | **Colar lista** e **colar horários** — cadastrar a equipe de uma vez com nome e CPF, e a entrada, o almoço e a saída de cada um |
| 15/12 | **Rosto que não confere é recusado**, vira alerta com quem o rosto parece ser, e sai um PDF das tentativas recusadas com as fotos |
| 15/12 | **Espelho do mês em PDF** de cada pessoa, também de quem não registrou |
| 15/12 | **Pacote "Só entrada e saída"** — a empresa pode contratar só o registro |
| 14/12 | **Registro de entrada e saída pela estação da loja**, com conferência do rosto e retenção das selfies por 5 anos |

O histórico completo está nos pull requests do
[backend](https://github.com/znt10/Cracha-back/pulls?q=is%3Apr+is%3Amerged) e do
[frontend](https://github.com/znt10/Cracha-front/pulls?q=is%3Apr+is%3Amerged).

---

## Em resumo

Rede de lojas pequena cuida do pessoal numa planilha: uma aba com as fichas,
outra com os desligamentos, outra com os uniformes, uma por mês para o VT e uma
"DASH" com fórmulas que só quem montou entende. A planilha guarda os dados, mas
não avisa nada. O contrato de experiência vence no dia 45 sem ninguém decidir,
as férias passam do prazo e são pagas em dobro, e o ASO de alguém expirou há
dois meses.

| | |
|---|---|
| 🪪 **Ficha completa** | dados, documentos, contato de emergência, conta salário, uniformes e o histórico de quem já saiu |
| ⏰ **Avisos antes do prazo** | contrato de experiência (45 e 90 dias), ASO vencendo, férias perto de vencer em dobro |
| 🗓️ **Escala da semana** | por loja e turno, com avisos quando uma regra não bate, mas sem bloquear quem monta |
| 🚌 **Vale-transporte do mês** | sugerido pelos dias de trabalho, descontados feriados, férias, afastamentos e faltas |
| 🕐 **Entrada e saída** | um celular fixo em cada loja: nome, PIN e selfie, com conferência do rosto e o espelho do mês em PDF |
| 📄 **Folha de pagamento** | lê os PDFs que a contabilidade manda, loja por loja |
| 📊 **Painel de gastos** | extras, VT, férias e faltas por mês e por loja, os mesmos números da aba DASH |

**Stack:** Django + DRF + MySQL no backend, Next.js 16 + TypeScript no
frontend, JWT em cookie HTTP-only, tudo em Docker.

---

## O que o RH acompanha

| Tela | O que responde |
|---|---|
| **Início** | o painel do RH: quem está ativo, o que vence logo, quanto se gastou por mês e por loja |
| **Entrada/saída** | quem ainda não chegou, as batidas do dia, as horas da semana, as correções e o espelho do mês |
| **Colaboradores** | a ficha de cada um; admissão, desligamento e a ficha que trava depois do fim do contrato |
| **Documentos** e **ASOs** | o que falta e o que está vencendo |
| **Uniformes** | as peças entregues a cada um, e a devolução |
| **Férias** | períodos aquisitivos, saldo, dias vendidos e o que vai vencer em dobro (art. 137) |
| **Afastamentos**, **Extras**, **Faltas** | o mês de cada pessoa e de cada loja |
| **Escala** | a semana de segunda a domingo, por loja e turno, e por pessoa |
| **Vale-transporte** | a sugestão do mês, com correção à mão, "não recebe" e "pago" |
| **Folha de pagamento** | a visão geral, a aba de cada loja e o detalhe do mês |
| **Lojas e cargos** | as lojas do cadastro e as lojas reais da escala |
| **Empresa** | equipe e as regras da empresa, como o valor da passagem e o desconto das faltas no VT |
| **Configurar o ponto** | as estações de cada loja, a jornada, o almoço, a tolerância e a retenção das selfies |
| **Mensalidade** | o que a empresa paga pelo Crachá, com pagamento pela InfinitePay |

### As regras ficam no código, não na cabeça de alguém

- **Férias:** a cada 12 meses de casa a pessoa ganha 30 dias, e a empresa tem
  os 12 meses seguintes para dar. Passou disso com saldo, as férias são pagas
  em dobro. Até 10 dias podem ser vendidos.
- **Contrato de experiência:** no dia 45 a empresa decide se prorroga e no dia
  90 se efetiva. Passou do dia sem decisão, a lei trata como prorrogado ou
  efetivado. Por isso o aviso vem **antes**.
- **Escala:** quem trabalha no domingo tem duas folgas na semana, cada pessoa
  trabalha no máximo um domingo por mês, domingo e feriado têm turno único, e
  cada loja precisa de gerente, fritador e atendente por turno. Cada regra vira
  um **aviso**, nunca um bloqueio. Quem monta a escala é o RH.
- **Ficha de quem saiu:** durante o aviso prévio a ficha ainda pode ser
  editada. Depois do fim do contrato ela fica só para leitura, salvo a
  devolução de uniforme, documento novo e o ASO demissional.

Essas contas ficam em funções puras (`ferias.py`, `asos.py`, `avisos.py`,
`escala.py`, `trava.py`), que recebem o dia de hoje em vez de ler o relógio. A
tela, o painel e um futuro lembrete por e-mail fazem a mesma conta.

---

## Entrada e saída

Cada loja tem um celular fixo, a **estação**, aberto só na tela de registro. A
pessoa escolhe o nome, digita o PIN e tira uma selfie.

- **Quem bateu é quem diz ser:** a selfie é comparada com a foto de referência
  da pessoa (a primeira foto, ou uma enviada pela gerência). Rosto de outra
  pessoa é recusado e vira alerta, com quem o rosto parece ser; a partir de 3
  PINs errados, também. As tentativas recusadas saem num PDF, com as fotos
  lado a lado.
- **Nada some:** batida nunca é apagada nem editada. Corrigir cria uma batida
  nova, com justificativa e autor, e a antiga fica no histórico.
- **As contas do dia:** hora fixa de entrada, jornada, almoço por tempo,
  tolerância, hora extra e quem ainda não chegou. Cada dia fecha sozinho e só
  depois soma a semana.
- **Cada pessoa no seu horário:** a empresa tem o padrão, e quem foge dele
  ganha um horário diferente (com ou sem intervalo, até uma data). A
  tolerância da entrada e a da saída são separadas, e a da entrada pode valer
  só para uma faixa de horário.
- **O ponto se arruma sozinho** nos erros de sempre: entrada esquecida ontem,
  registro repetido logo depois da entrada, intervalo que devia ser entrada.
  Extra só conta depois da saída normal, e só para quem pode fazer extra.
- **O espelho do mês** sai em PDF, o mesmo para a empresa e para o
  funcionário, com cada ajuste e a impressão digital (SHA-256) de cada foto.
- **LGPD:** aviso antes da selfie, selfies apagadas depois do prazo da empresa
  (5 anos por padrão) e a foto de referência apagada no desligamento.
- **Pacote "Só entrada e saída":** a empresa pode contratar só o registro, sem o
  resto do RH.

> É **controle interno** da empresa, não ponto eletrônico oficial (não segue a
> Portaria 671). Veja [as notas jurídicas](docs/juridico-registro.md).

---

## Telas

<table>
  <tr>
    <td width="50%"><img src="docs/img/inicio.png" alt="Início do RH"><br><sub><b>Início</b> — quem chegou e o que vai vencer</sub></td>
    <td width="50%"><img src="docs/img/registros.png" alt="Registros do dia"><br><sub><b>Entrada/saída</b> — as batidas do dia, por loja</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/horas-da-semana.png" alt="Horas da semana"><br><sub><b>Horas da semana</b> — quanto cada um trabalhou e o que falta</sub></td>
    <td><img src="docs/img/ficha.png" alt="Ficha do colaborador"><br><sub><b>Ficha</b> — contrato, experiência e o que a pessoa tem pendente</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/colaboradores.png" alt="Colaboradores"><br><sub><b>Colaboradores</b> — a equipe, com importar planilha e colar lista</sub></td>
    <td><img src="docs/img/ferias.png" alt="Férias"><br><sub><b>Férias</b> — quem está vencendo e quem já venceu em dobro</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/escala.png" alt="Escala da semana"><br><sub><b>Escala</b> — a semana por loja e turno, com os avisos das regras</sub></td>
    <td><img src="docs/img/vale-transporte.png" alt="Vale-transporte"><br><sub><b>Vale-transporte</b> — a sugestão do mês, por loja e por pessoa</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/asos.png" alt="ASOs"><br><sub><b>ASO</b> — vencidos e vencendo nos próximos 30 dias</sub></td>
    <td><img src="docs/img/extras.png" alt="Extras"><br><sub><b>Extras</b> — domingos, feriados e turnos a mais, pagos e a pagar</sub></td>
  </tr>
  <tr>
    <td><img src="docs/img/uniformes.png" alt="Uniformes"><br><sub><b>Uniformes</b> — o que está com cada um e o que falta devolver</sub></td>
    <td><img src="docs/img/afastamentos.png" alt="Afastamentos"><br><sub><b>Afastamentos</b> — atestados, INSS e licenças</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/img/estacao-escolha.png" alt="Escolha do uso do aparelho" width="19%">
  <img src="docs/img/estacao-ativar.png" alt="Ativar o celular com o código" width="19%">
  <img src="docs/img/estacao-pin.png" alt="Digitar o PIN" width="19%">
  <img src="docs/img/estacao-selfie.png" alt="Selfie no contorno do rosto" width="19%">
  <img src="docs/img/estacao-registrada.png" alt="Entrada registrada" width="19%">
</p>
<p align="center"><sub>A estação no celular da loja: ativar uma vez, e depois nome, PIN e selfie. Na entrada atrasada, a tela já diz quanto a pessoa fica a mais.</sub></p>

---

## Importar sem recomeçar

Ninguém troca de sistema se tiver de redigitar duzentas fichas. O Crachá lê a
planilha de RH que a empresa já usa (`.xlsx`):

- cada coluna é achada pelo **nome do cabeçalho**, não pela posição.
  "Admissão", "ADMISSAO" e "Admissao " são a mesma coluna, e uma coluna a mais
  no meio não desloca nada;
- importa a aba principal (as fichas) e, se existirem, as de contatos,
  desligamentos e uniformes, casadas pelo nome;
- o mesmo vale para a planilha do vale-transporte;
- para quem só tem a relação de empregados, dá para **colar a lista** de nome e
  CPF, e também os horários de cada pessoa (entrada, almoço e saída).

**Sempre em duas fases.** `analisar` só lê e mostra o que faria, inclusive as
linhas de quem não está no cadastro e as datas que não fazem sentido, com o
campo para corrigir. Nada entra no banco antes de o RH ver a prévia.

---

## Folha de pagamento

O RH aponta a pasta de uma loja com os PDFs da contabilidade, e o Crachá
classifica cada arquivo antes de gravar:

| Estado | O que acontece |
|---|---|
| `NOVO` | entra |
| `IGUAL` | o mês já está importado com o mesmo valor (uma reimpressão); pula |
| `SUBSTITUI` | o mês já está importado com outro valor; só entra se o RH marcar |
| `REPETIDO_NA_PASTA` | dois PDFs do mesmo mês; fica o de emissão mais recente |
| `OUTRA_LOJA` | o CNPJ ou a filial não são desta loja; não entra |
| `MISTO` | Matriz e Filial no mesmo PDF; entra só a parte desta loja |
| `ILEGÍVEL` | não é um extrato da contabilidade; não entra |

A loja guarda a "assinatura" (CNPJ + filial) na primeira importação, e a partir
daí reconhece os PDFs que são dela.

---

## Arquitetura

```text
                       RH / gerência
                    (login, JWT em cookie)
                             │
                             ▼
              ┌───────────────────────────────────┐
              │   Frontend — Next.js 16             │
              │   proxy.ts: rotas por cargo         │
              │   /backend/* → rewrite para a API   │
              └─────────────────┬─────────────────┘
                                │  mesmo domínio: os cookies HTTP-only
                                │  do Django viram first-party
                                ▼
              ┌───────────────────────────────────┐
              │   Backend — Django + DRF            │
              │   empresa sempre do login,          │
              │   nunca do corpo da requisição      │
              │   openpyxl (planilha) ·             │
              │   pdfplumber (folha)                │
              └─────────────────┬─────────────────┘
                                ▼
                         ┌────────────┐
                         │   MySQL     │
                         └────────────┘
```

**Várias empresas, isoladas na API.** Cada empresa cliente é uma `Conta`, e
cada ViewSet herda o `EscopoDaConta`: quem chamar a API direto continua vendo
só a própria empresa. A mensalidade de cada empresa é registrada pelo dono da
plataforma, que a empresa vê como aviso no painel.

---

## Como está organizado

Este repositório é o guarda-chuva: a apresentação do projeto, as imagens e os
documentos. O código fica em dois repositórios independentes:

| Repositório | O que é |
|---|---|
| [znt10/Cracha-back](https://github.com/znt10/Cracha-back) | Django + DRF + MySQL |
| [znt10/Cracha-front](https://github.com/znt10/Cracha-front) | Next.js 16 + React 19 + TypeScript |

Para rodar, clone os dois dentro da pasta `Cracha`, como `backend/` e `frontend/`
(o `.gitignore` daqui ignora as duas):

```text
Cracha/
├── backend/    ← clone do Cracha-back
└── frontend/   ← clone do Cracha-front
```

Os dois nasceram do `boilerplate_back` e do `boilerplate_front`, extraídos do
[FechaCaixa](https://github.com/znt10/FechaCaixa). Login, cargos, isolamento
por empresa, recuperação de senha, limite por IP e deploy no Coolify vêm de lá.
Os READMEs de cada lado ainda descrevem essa base.

O backend sobe e testa **sozinho**. O front depende dele, não o contrário.

---

## Quick start

### Pré-requisitos

- **Docker** e **Docker Compose**
- **Git**

### Clonar

```bash
git clone https://github.com/znt10/Cracha.git
cd Cracha
git clone https://github.com/znt10/Cracha-back.git backend
git clone https://github.com/znt10/Cracha-front.git frontend
```

### Backend primeiro

```bash
cd backend
cp .env.example .env      # o arquivo documenta cada variável
docker compose up -d --build
```

Ao subir, o entrypoint aplica as migrations, cria os grupos e o superusuário a
partir do `.env`.

| Onde | URL |
|---|---|
| API | http://localhost:8000 |
| Swagger | http://localhost:8000/api/schema/swagger/ |
| Admin Django | http://localhost:8000/admin/ |

### Frontend

O front entra na rede do compose do backend, então o backend precisa estar de pé:

```bash
cd ../frontend/frontend
cp .env.example .env.local
docker compose up --build
```

Abra http://localhost:3000 e entre com o `DJANGO_SUPERUSER_EMAIL` e a senha do
`.env` do back. Você entra como dono da plataforma: crie a empresa e o primeiro
gerente, e importe a planilha de RH pela tela **Colaboradores**.

### Testar

```bash
cd backend           && docker compose exec api python manage.py test app --noinput
cd frontend/frontend && npm test
```

---

## Tecnologias

**Backend:** Python, Django, Django REST Framework, SimpleJWT (cookie
HTTP-only), MySQL, openpyxl (planilhas), pdfplumber (folha), reportlab (PDF do espelho), Docker Compose

**Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4,
TanStack Query, Vitest, PWA

**Deploy:** Coolify

---

## Licença

MIT. Veja o arquivo `LICENSE` em cada repositório
([backend](https://github.com/znt10/Cracha-back/blob/master/LICENSE),
[frontend](https://github.com/znt10/Cracha-front/blob/main/LICENSE)).

---

<p align="center">
  Feito por <a href="https://github.com/znt10">znt10</a>
</p>
