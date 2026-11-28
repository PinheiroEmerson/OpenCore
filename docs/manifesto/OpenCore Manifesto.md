OpenCore Manifesto

**v0.4-final**

**Status**  
FINAL

Propósito

Preservar e evoluir o domínio. Não preservar software, linguagem, framework, banco de dados ou tecnologia específica.

Preâmbulo (A Origem: LTV)

O OpenCore não é uma invenção isolada. Ele é a materialização operacional da **LTV (Linguagem de Transformações Verificáveis)**. A LTV estabeleceu a hipótese filosófica: a realidade é composta por transformações verificáveis, não por dados. O OpenCore pegou essa hipótese e a transformou em um método de engenharia de domínio.

- **Agente** (LTV) → **Ator** (Quem)

- **Ação** (LTV) → **Manipulação** (O que pode ser feito)

- **Alvo** (LTV) → **Conceito** (O que existe)

- **Evidência** (LTV) → **Evidência** (Quem, Quando, Como)

- **Consequência** (LTV) → **Transição** (O que mudou) + **Propósito** (Por quê mudou)

Fundamentos

> 1\. O negócio é o centro.
>
> 2\. Conceitos são permanentes.
>
> 3\. Implementações são transitórias.
>
> 4\. Crescimento por adição, não por reescrita.
>
> 5\. Toda manipulação deve ser rastreável.

Núcleo do Manifesto

Conceitos + Manipulações

Critério de Pertinência ao Núcleo

Um elemento só permanece no manifesto quando é aplicável a qualquer domínio de negócio analisado.  
Elementos válidos apenas para contextos específicos devem existir na modelagem do domínio, não no manifesto.

Camadas

O manifesto se aplica através de quatro camadas distintas, em ordem:  
**Manifesto → Instanciação → Modelagem → Verbalização**

- **Manifesto**: Define o que é permanente: Conceitos, Manipulações, Transições, Evidências e a Gramática Universal. Não contém domínio específico.

- **Instanciação**: Define o recorte de um domínio. É decisão deliberada. Define fronteira.

- **Modelagem**: Descreve os Conceitos e Manipulações dentro da fronteira declarada. É descoberta. Cresce por adição.

- **Verbalização**: Expressa a modelagem em alguma linguagem ou mecanismo. É o meio de execução. Nunca é o core.

Regra de Fronteira

Instanciação define fronteira. Modelagem cresce dentro da fronteira. Mudar fronteira é decisão deliberada. Crescer dentro da fronteira é adição natural.

Definição de Conceito

Um conceito deve existir independentemente de qualquer tecnologia, mecanismo ou forma de implementação.

Princípio da Independência Conceitual

Se a existência de algo depende de uma implementação específica, então esse algo não é um conceito, mas a própria implementação.

Teste de Identificação Conceitual

Se a implementação desaparecer, a ideia continua existindo? Se sim, é candidata a conceito. Se não, trata-se de implementação, mecanismo ou detalhe operacional. Este teste é permanente e se aplica a toda e qualquer inclusão no núcleo.

Manipulações

Manipulação é ação aplicada sobre um conceito. Toda manipulação produz uma transição de estado sobre o conceito manipulado.

Transições e Evidências

Toda transição deve ser explicável por evidências mínimas: Quem, Quando, Por quê e Como.  
O "Por quê" é o propósito da transição. Ele responde por que a transição existe dentro do domínio, e não apenas o que aconteceu.  
**Uma transição sem propósito é registro. Uma transição com propósito é domínio.**  
O manifesto preserva domínio, não registro.

Observação sobre Auditoria

Auditoria não é camada. Surge naturalmente da rastreabilidade das manipulações e transições. Quando toda manipulação gera uma transição rastreável, a auditoria emerge naturalmente das evidências produzidas.

Gramática Universal

A verbalização de qualquer domínio, em qualquer área, responde a cinco perguntas:

> 1\. O que existe?
>
> 2\. O que pode ser feito?
>
> 3\. O que mudou?
>
> 4\. Quem pode dizer que mudou?
>
> 5\. Por que mudou?  
> Essas perguntas são declarativas. Não exemplificadas. Exemplos pertencem à Modelagem de cada domínio.

O Que Está Fora do Núcleo

Tecnologias, linguagens, protocolos, persistência, interfaces, frameworks, mecanismos e detalhes operacionais.

Gestão de Mudanças Minimalista

Toda mudança deve responder:

- O que mudou?

- Por que mudou?

- O que foi afetado?

- Trata-se de Correção, Evolução ou Revisão de Domínio?

Regra Suprema

**O domínio deve sobreviver. Implementações são substituíveis.**

Validação

O manifesto foi aplicado a Banco, Hospital, Escola, Locadora, Loja e RH.

Decisões de Arquitetura

> 1\. **Onde mora o modelo?** O modelo não mora no código. Mora no documento de Domínio (Instanciação + Modelagem Conceitual). O código é apenas a Verbalização transitória desse modelo.
>
> 2\. **A Verbalização é gerada ou escrita?** Atualmente, é escrita por humanos seguindo o Padrão de Verbalização. A padronização rígida foi desenhada para que, no futuro, IAs possam gerar o código sem alucinar, mas hoje a execução é manual.
>
> 3\. **O Banco é real ou didático?** É uma simulação realística. O Domínio Banco não é um brinquedo; ele carrega regras reais de mercado (FEBRABAN, LGPD, limites financeiros). É didático no escopo (mínimo), mas real na substância.

Anexos

- **Anexo A**: Decisões de Simplificação do Manifesto.

- **Anexo B**: Inclusão do Princípio da Independência Conceitual.

- **Anexo C**: Por que a Cadeia de Camadas Existe.

- **Anexo D**: Por que a Linguagem Nunca é o Core.

- **Anexo E**: Por que o Manual Fica para Depois.

- **Anexo F**: Representação Visual do Manifesto (documento separado).

Acervo e Evolução

- **v0.1-draft-r1**: consolidação inicial do manifesto e decisões de simplificação.

- **v0.2-draft-congelado**: inclusão do Princípio da Independência Conceitual.

- **v0.3-draft**: formalização da cadeia de camadas, promoção do Teste de Identificação ao núcleo, explicitação da Gramática Universal.

- **v0.4-final**: Inclusão do Preâmbulo LTV, Definição da Twilight Zone, respostas às 3 Perguntas Táticas (Decisões de Arquitetura), e sincronização com o ecossistema completo.

Pendências Registradas

- Representação visual (Anexo F): mantida em documento separado. Formato e ferramenta a definir.

Nota Final

Este manifesto não descreve tecnologia. Descreve o que permanece quando a tecnologia muda.
