# Registro de entrada/saída: notas jurídicas

> Anotado em 19/12/2026, numa conversa com a skill `advogado-especialista`.
> **É pesquisa, não parecer.** Confirmar com um advogado trabalhista antes de
> vender ou de mudar regras.

## 1. Vender como "não oficial"

O Crachá é **controle interno** da empresa, não ponto eletrônico oficial. O
código já diz isso no painel, no PDF do espelho e nos comentários
(`Cracha-back/backend/app/models.py`, perto de `Estacao`).

- **Até 20 empregados no estabelecimento:** a empresa não é obrigada a ter
  ponto (CLT art. 74, §2º, redação da Lei 13.874/2019). O Crachá serve sem
  problema.
- **Mais de 20 empregados:** a empresa é obrigada a ter ponto conforme a
  Portaria MTP 671/2021. Só com o Crachá, ela:
  - pode levar multa da fiscalização (CLT art. 75);
  - num processo, corre o risco de o juiz desconsiderar os registros. Aí vale a
    jornada que o empregado alegar, até prova em contrário (Súmula 338 do TST).
- O risco é do cliente, mas ele cobra de quem vendeu se tiver sido vendido como
  ponto.

**Como se proteger na venda:**
- uma cláusula no contrato e um aviso na página de venda: "controle interno, não
  substitui o registro de ponto oficial";
- nunca chamar de "ponto eletrônico" na propaganda (CDC art. 37, propaganda
  enganosa).

**Caminho futuro:** o software pode virar ponto oficial do tipo **REP-P** da
Portaria 671. Para isso precisa de registro no INPI, certificado de
conformidade, comprovante para o empregado e os arquivos AFD/AEJ da
fiscalização. Abriria o mercado de empresas com mais de 20 empregados.

## 2. Tolerância (CLT art. 58, §1º, e Súmula 366 do TST)

A regra da lei: variações de **até 5 min por marcação**, com **máximo de 10 min
por dia**, não contam. **Passou disso, conta o tempo todo**, não só o excesso.

O que o código faz hoje (`Cracha-back/backend/app/registro.py`):

| | Hoje | Pela súmula | Situação |
|---|---|---|---|
| **Saída** (`extra_da_saida`) | dentro da tolerância conta 0; passou, conta tudo | igual | ✅ certo |
| **Entrada** (`atraso_da_entrada`) | passou da tolerância, compensa **só o excesso** (5 min de tolerância, chegou 8 atrasado, compensa 3) | compensaria os 8 | ⚠️ diferente |
| **Limite do campo** (`registro_tolerancia_minutos`, `registro_tolerancia_saida_minutos`) | aceita até 60 min | 5 por marcação, 10 por dia | ⚠️ diferente |
| **Saiu antes** | cada minuto conta, sem tolerância | | mais rígido que a súmula |

- **Não acumula entre os dias:** cada jornada é fechada sozinha e só depois
  somada na semana (`registro_semana.py`). Ficar 4 min a mais todo dia dentro da
  tolerância dá zero e não vira saldo para sair mais cedo na sexta.
- **Sem hora fixa de entrada** não há atraso, então a tolerância da entrada não
  se aplica. O código já faz assim.
- A Súmula 449 do TST diz que convenção coletiva não pode aumentar esse limite.
  A reforma de 2017 (CLT art. 611-A) reabriu a discussão: perguntar ao advogado.

**Decisão:** por enquanto **não mudar o código**. Se mudar, a correção é pequena:
a entrada passa a compensar o atraso inteiro e os campos ficam limitados a 5.

## 3. O funcionário saber da tolerância

**Decisão do dono do produto:** **não mostrar** a tolerância ao funcionário, para
ele não passar a chegar 5 min atrasado todo dia.

- Não é ilegal: não há regra que obrigue a avisar, e a tolerância já está na lei.
- O que protege a empresa num processo é o **espelho do mês assinado** pelo
  funcionário. O sistema já gera esse PDF (`registro_pdf.py`), e não precisa
  explicar a regra de tolerância nele.
- Registro que o funcionário nunca viu nem assinou vale menos como prova.
- Pela LGPD (art. 18), ele tem direito de ver os próprios dados, e as batidas
  são dados dele. Se pedir, a empresa tem que mostrar.

## 4. Ajuste automático de batidas

O comando `refazer_entradas_esquecidas` muda o tipo da batida sozinho. O
histórico fica guardado (a original vira AJUSTADA e a nova é MANUAL, com
justificativa), mas num processo uma alteração automática pode parecer
manipulação.

**Sugestão:** exigir a confirmação de um gestor em cada ajuste, ou contar com o
espelho assinado.

**Já está bom:** batida nunca é apagada nem editada; toda correção vira uma
batida nova com justificativa e autor.

## 5. LGPD: rosto e localização

O rosto é **dado biométrico, sensível** (LGPD arts. 5º, II, e 11).

**Já está bom:**
- o aviso antes da selfie (`aviso_lgpd` em `registro.py`);
- a foto de referência apagada no desligamento;
- a retenção das selfies de 5 anos, o prazo para cobrar direitos trabalhistas
  (CF art. 7º, XXIX), com apagamento diário pelo comando
  `apagar_selfies_vencidas`.

**Falta:**
- indicar a base legal: prevenção à fraude na identificação (art. 11, II, "g");
- recomendar ao cliente um relatório de impacto à proteção de dados (RIPD);
- avisar que a **localização** da batida também é dado pessoal.

## 6. Pendências

- [ ] Confirmar tudo com um advogado trabalhista.
- [ ] Cláusula "controle interno" no contrato e na página de venda.
- [ ] Decidir se a regra da entrada e o limite de 5 min seguem a Súmula 366.
- [ ] Colher a assinatura do espelho todo mês.
- [ ] Confirmação do gestor nos ajustes automáticos.
- [ ] Base legal da biometria e menção à localização no aviso da LGPD.
- [ ] Estudar o REP-P para atender empresas com mais de 20 empregados.
