Cartilha de Uso — OpenCore

**v0.6-final**

**Status**  
FINAL

Para quem é esta cartilha

Para quem nunca usou o OpenCore Manifesto. Para quem já usou, mas quer relembrar a ordem. Para quem quer entender como os artefatos se conectam.

O que é o OpenCore

OpenCore é uma ferramenta de modelagem de domínio de negócio. Ele não é framework, não é linguagem, não é tecnologia. Ele define o que é permanente (Conceito + Manipulação) e o que é transitório. O objetivo é preservar e evoluir o domínio — não preservar software.

Os artefatos

O OpenCore é composto por sete artefatos:

> 1\. **LTV (Linguagem de Transformações Verificáveis)**: O documento filosófico precursor. A base conceitual.
>
> 2\. **Manifesto**: Define o permanente (Conceito, Manipulação, Transição, Evidência, Camadas, Gramática Universal, Regra Suprema).
>
> 3\. **Anexo F**: Representação visual do manifesto.
>
> 4\. **Cartilha de Uso**: Este documento. Explica como aplicar.
>
> 5\. **Domínio**: Exemplos: Domínio Banco, Domínio Locadora. Contém Instanciação, Modelagem e Detalhes do Domínio.
>
> 6\. **Padrão de Verbalização**: Define as regras de como traduzir o Domínio para a linguagem final (ex: COBOL).
>
> 7\. **Mapa de Artefatos**: Documento de controle que registra a versão e o status de todos os outros artefatos.

Ordem de leitura

> 1\. Leia a LTV (opcional, para contexto filosófico).
>
> 2\. Leia o Manifesto.
>
> 3\. Veja o Anexo F (se quiser visual).
>
> 4\. Leia esta Cartilha.
>
> 5\. Veja um Domínio (Banco ou Locadora) como exemplo.
>
> 6\. Consulte o Padrão de Verbalização antes de codificar.
>
> 7\. Consulte o Mapa de Artefatos para saber o que está vigente.

Ordem de aplicação

- **Passo 1 — Escolher o domínio**: Decida o recorte. Ex: Banco. Hospital. Escola. Locadora.

- **Passo 2 — Instanciar**: Defina a fronteira: O que entra, O que não entra, Atores, Motivo, Fronteira declarada.

- **Passo 3 — Modelar Conceitos**: Liste candidatos a Conceito. Aplique o Teste de Identificação.

- **Passo 4 — Modelar Manipulações**: Toda Manipulação deve ser expressa como ação sobre um Conceito nomeado.

- **Passo 5 — Registrar Evidências**: Toda Manipulação produz Transição. Toda Transição deixa Evidência (Quem, Quando, Por quê, Como).

- **Passo 6 — Twilight Zone e Pendências**: O que não foi resolvido, registre como exceção ou pendência.

  - *Definição de Twilight Zone*: É o território além da fronteira declarada. Surge quando uma Manipulação atinge um Alvo que pertence a outro domínio. O domínio local registra a Evidência da ação (a saída/origem), mas não modela o destino nem as regras externas. Ex: Transferência Externa no Banco.

- **Passo 7 — Materializar a Modelagem**: Salve junto com a Instanciação. Um domínio, um documento.

- **Passo 8 — Verbalizar**: Tradução para a linguagem final. Consulte o Padrão de Verbalização.

Princípios de aplicação

> 1\. Complexidade excessiva é sinal de modelagem errada.
>
> 2\. Crescimento por adição, não por reescrita.
>
> 3\. Um Conceito pode ter várias instâncias.
>
> 4\. Ator não é Conceito.
>
> 5\. Evidência não é Conceito.

O que evitar

> 1\. Criar Conceito sem passar no Teste.
>
> 2\. Criar camada intermediária.
>
> 3\. Confundir domínio com manifesto.
>
> 4\. Testar o manifesto além do escopo.
>
> 5\. Fazer meta-discurso.

Quando o manifesto evolui

O manifesto evolui quando um aprendizado se prova universal, uma nova camada é necessária, ou um Conceito universal aparece. Não evolui quando é específico de um domínio, é meta-discurso ou é parafernalha.
