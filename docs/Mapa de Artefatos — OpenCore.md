Mapa de Artefatos — OpenCore

**v0.9-final**

**Status**  
FINAL

**Objetivo deste documento**  
Registrar o estado atual dos artefatos do OpenCore, o que já foi materializado, o que está pendente e o que foi descartado.

Artefatos vivos

> 0\. **LTV (Linguagem de Transformações Verificáveis)**

- **Versão**: v0.3-draft (Documento de Pesquisa)

- **Status**: Materializado

- **O que contém**: A base filosófica e a hipótese das transformações verificáveis (Agente → Ação → Alvo → Evidência → Consequência).

> 1\. **OpenCore Manifesto**

- **Versão**: v0.4-final

- **Status**: Materializado

- **O que contém**: Preâmbulo LTV, Propósito, Fundamentos, Núcleo, Camadas, Teste de Identificação, Gramática Universal, Regra Suprema, Decisões de Arquitetura, Anexos A a E.

> 2\. **Anexo F — Representação Visual**

- **Versão**: v0.4-final

- **Status**: Materializado

- **O que contém**: Fluxos 1 a 4 do manifesto.

> 3\. **Domínio: Banco**

- **Versão**: v0.4-final

- **Status**: Materializado

- **Conceito Central**: Conta.

- **O que contém**: Instanciação, Modelagem Conceitual, Detalhes do Domínio, Pendências de Modelagem, Twilight Zone.

> 4\. **Domínio: Locadora**

- **Versão**: v0.2-draft (A ser atualizado para v0.3-final)

- **Status**: Materializado

- **Conceito Central**: Veículo.

> 5\. **Cartilha de Uso**

- **Versão**: v0.6-final

- **Status**: Materializado

- **O que contém**: Artefatos (agora 7, incluindo a LTV), Ordem de leitura, Ordem de aplicação, Definição de Twilight Zone, Princípios, O que evitar.

> 6\. **Padrão de Verbalização COBOL**

- **Versão**: v0.7-final

- **Status**: Materializado

- **O que contém**: Regras de arquitetura, prefixos, 88-levels, copybooks, códigos de retorno, EVENT-ID, layout da evidência, regra de paridade, centralização da evidência e recursos modernos.

> 7\. **Notas de Aplicação do Manifesto**

- **Status**: Descartado (Deletado)

- **Motivo**: Aprendizados emergem naturalmente do domínio.

Progresso de Validação

O manifesto foi aplicado em dois domínios: Banco e Locadora. O padrão de "1 Conceito central" se confirmou. A Verbalização iniciou com a definição do Padrão COBOL e a preparação da arquitetura de evidência.

Pendências maiores

> 1\. Iniciar a Verbalização prática do Domínio Banco (criar os primeiros programas e copybooks em GnuCOBOL).
>
> 2\. Testar o manifesto em um terceiro domínio (opcional).

Evolução do Documento

- **v0.1 a v0.8**: Iterações de sincronização dos artefatos.

- **v0.9-final**: Inclusão da LTV como artefato fundamental (artefato 0), sincronização de todas as versões para o estado final do ecossistema (v0.4 do Manifesto, v0.6 da Cartilha, etc.) e encerramento dos gaps de arquitetura.
