Domínio: Banco

**v0.4-final**

**Status**  
FINAL

**Referência**  
Este documento aplica o OpenCore Manifesto v0.4-final.

Instanciação

**Tipo**: Banco comercial mínimo, com operações essenciais.

**O que entra**:

- Abrir conta

- Depositar

- Sacar

- Transferir

- Consultar saldo

- Encerrar conta

**O que não entra (por enquanto)**:

- Empréstimo, Investimento, Câmbio, Cartão de crédito, Seguros, Tarifas complexas.

**Atores**:

- Cliente, Operador, Sistema automático.

**Motivo do recorte**: Iniciar o teste do manifesto sem complexidade desnecessária. Crescimento por adição. Se falhar, falha pequeno.

**Fronteira declarada**: Qualquer coisa fora da lista "O que entra" pertence a outro domínio ou a uma futura expansão deliberada.

Modelagem Conceitual

**Convenção do Domínio**: Toda Manipulação deve ser expressa como ação sobre um Conceito nomeado.

**Conceito**:

- **Conta**: Conceito central do domínio Banco. Único Conceito identificado até o momento. Conta é o substrato onde as movimentações acontecem. Toda Manipulação age sobre Conta. Conta não tem dono, não tem proprietário. Tem Evidência de quem se relaciona com ela.

**Manipulações**:

- **Abrir**: Age sobre Conta.

- **Depositar**: Age sobre Conta.

- **Sacar**: Age sobre Conta.

- **Transferir**: Age sobre Conta (duas instâncias — origem e destino). *Transferência Interna*: duas Contas do mesmo banco. *Transferência Externa*: uma Conta do banco (origem) e destino em outro domínio (Twilight Zone).

- **Consultar**: Age sobre Conta.

- **Encerrar**: Age sobre Conta.

**Evidências**:

- Toda Manipulação produz Transição. Toda Transição deixa Evidência. Evidência mínima: Quem, Quando, Por quê, Como.

- **Transação**: É Evidência. É o registro do que aconteceu. Não é Conceito, não é Manipulação.

- **Movimentação**: É Manipulação. É a ação de mover algo na Conta. Não é Conceito.

- **Proprietário, Dono, Vínculo, Terceiro**: São relações. Não são Conceitos. São Evidência de quem se relaciona com a Conta.

Detalhes do Domínio

*(Atributos, regras de negócio e estrutura de evidência, capturados na conversa com o dono do negócio. São necessários para a Verbalização, mas não são Conceitos Universais.)*

**Atributos Essenciais**:

- Conta: Número da Conta, Saldo, Status (Ativa / Encerrada).

- Atores: Cliente (Nome, CPF, Endereço), Operador (Matrícula).

- Transação: Valor, Data e Hora, Canal, Tipo de Transação, Histórico.

**Tabelas de Domínio (A Fonte da Paridade)**:

- **Tabela de Canais**: 01 = Caixa, 02 = ATM, 03 = App, 04 = Web, 05 = Terminal.

- **Tabela de Tipos de Transação**: 01 = Depósito, 02 = Saque, 03 = Transferência, 04 = Pagamento.

**Regras de Negócio**:

- Saque: limitado ao saldo disponível. Proibido valores negativos.

- Depósito: proibido valores negativos.

- Encerramento: conta com status "Encerrada" não movimenta. O encerramento só é permitido se o saldo for zero.

- Transferência Interna: o dinheiro não pode sumir no meio do caminho.

- Transferência Externa: o débito é feito primeiro. Se o outro banco rejeitar, o valor retorna para a conta de origem (retorno). O retorno não pode ser duplicado.

- **Limite de Transferência**: acima de R$`5.000exigeautoriza\overset{\backslash c}{c}\widetilde{a}o;acimadeR`$ 50.000 exige gerente e compliance.

- Limite de Saque (ATM): R\$ 1.000 por dia por cartão.

- Retorno de Transferência Externa: deve registrar o motivo da rejeição usando a lista de códigos padronizada (FEBRABAN).

- Informação ao Cliente: O cliente deve ser informado em caso de rejeição e retorno de transferência externa.

- Regra de Paridade e Histórico: A descrição do Histórico da Transação NUNCA é digitada pelo cliente. Ela é gerada pelo sistema, obrigatoriamente, concatenando a Descrição do Tipo de Transação + a Descrição do Canal.

**Estrutura da Evidência (Regras de Domínio)**:

- Tipos de Evidência: Movimento, Acesso, Cadastro.

- Correlação: Toda Evidência de uma mesma operação deve possuir o mesmo identificador de operação (EVENT-ID).

- Campo Obrigatório "Como": A Evidência deve registrar o Canal de origem.

- Política de Retenção: Evidência de Movimento (5 anos), de Acesso (2 anos), de Cadastro (conforme legislação).

- Regra de Acesso (LGPD): Consulta de Evidência por CPF é restrita a funcionários autorizados. O Cliente não acessa diretamente.

- Rastro de Consulta: Toda consulta de Evidência gera uma nova Evidência de Acesso.

**Pendências de Modelagem**:

- Tarifa, Juros, Multa, IOF, Ocorrência, Conciliação, Estorno, Nota retida, Depósito não registrado, Valor a identificar, Prazos de guarda, Transferência agendada.
