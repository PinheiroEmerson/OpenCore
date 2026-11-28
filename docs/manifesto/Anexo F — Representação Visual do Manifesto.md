Anexo F — Representação Visual do Manifesto

**OpenCore Manifesto v0.4-final**

**Status**  
FINAL

**Nota**  
Este documento é o Anexo F do OpenCore Manifesto v0.4-final. A representação visual é mantida em documento separado para preservar a legibilidade do manifesto.

Como ler este anexo

Os quatro fluxos, juntos, contam a história completa do manifesto:

- **Fluxo 1** mostra o que o manifesto é.

- **Fluxo 2** mostra como o manifesto é aplicado.

- **Fluxo 3** mostra o que pertence e o que não pertence ao núcleo.

- **Fluxo 4** mostra como o manifesto evoluiu até aqui.

Fluxo 1 — O Cerne

> 1\. **REGRA SUPREMA**: O domínio deve sobreviver. Implementações são substituíveis.
>
> 2\. **NÚCLEO**: Conceitos + Manipulações. (Conceito = o que existe; Manipulação = o que pode ser feito).
>
> 3\. **TRANSIÇÃO E EVIDÊNCIAS**: Toda manipulação produz uma transição. Toda transição deixa evidências (Quem / Quando / Por quê / Como).
>
> 4\. **TESTE DE IDENTIFICAÇÃO**: Se a implementação desaparecer, a ideia continua existindo? SIM → Conceito; NÃO → implementação.
>
> 5\. **CAMADAS**: Manifesto → Instanciação → Modelagem → Verbalização.
>
> 6\. **GRAMÁTICA UNIVERSAL**: O que existe? O que pode ser feito? O que mudou? Quem pode dizer que mudou? Por que mudou?

Fluxo 2 — Aplicação

> 1\. **DOMÍNIO ESCOLHIDO**: Exemplo: Banco.
>
> 2\. **INSTANCIAÇÃO**: Define fronteira (decisão).
>
> 3\. **MODELAGEM**: Quais Conceitos e Manipulações existem? Cresce por adição (descoberta).
>
> 4\. **TESTE DE IDENTIFICAÇÃO**: Isso sobrevive sem implementação? SIM → entra no núcleo.
>
> 5\. **VERBALIZAÇÃO**: COBOL, JSON, REST, o que for. Meio de execução. Nunca o core.
>
> 6\. **TRANSIÇÕES + EVIDÊNCIAS**: Auditoria emerge naturalmente.

Fluxo 3 — Dentro vs Fora

- **DENTRO**: Conceito, Manipulação, Transição, Evidência (Quem / Quando / Por quê / Como). Permanece. Sobrevive à implementação.

- **FORA**: Tecnologia, Linguagem, Protocolo, Persistência, Interface, Framework, Mecanismo, Detalhe operacional. Substituível.

- **CRITÉRIO DE PERTINÊNCIA**: Aplicável a QUALQUER domínio? → DENTRO. Só para contextos específicos? → FORA (vai pra Modelagem).

Fluxo 4 — Evolução das Versões

- **v0.1 (DNA)**: Conceitos, Manipulações, Rastreabilidade, Regra Suprema.

- **v0.2 (Refinamento)**: Princípio da Independência Conceitual.

- **v0.3 (Estrutura)**: Camadas, Gramática, Teste promovido, Critério de Pertinência.

- **v0.4 (Consolidação)**: Preâmbulo LTV, Decisões de Arquitetura, Twilight Zone.

- **CONVERGÊNCIA**: As versões convergem para o MANIFESTO VIVO (30+ anos).
