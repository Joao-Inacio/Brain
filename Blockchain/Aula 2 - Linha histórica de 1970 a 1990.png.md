## Objetivo da aula

Mapear a evolução histórica das tecnologias de criptografia e as ideias de privacidade entre 1970 e 1990, mostrando que o Blockchain não surgiu do nada, mas foi construído sobre décadas de tentativas, erros e avanços em computação.

## Resumo

Esta aula constrói a "linha do tempo" que preparou o terreno para o surgimento da Web3. O professor demonstra que a ideia de um dinheiro digital seguro vem sendo testada há muito tempo.

Tudo começa em 1976 com a criação da Criptografia de Chaves Públicas, uma invenção matemática que permitiu a comunicação segura no meio digital. Nas décadas de 80 e 90, surgiram as primeiras tentativas de criar moedas eletrônicas, como o eCash e o e-gold. No entanto, todas falharam por um motivo fundamental: eram sistemas centralizados, dependentes de uma única empresa para funcionar.

Paralelamente, a popularização da internet nos anos 90 concentrou o controle da informação nas mãos de grandes corporações. Em resposta a isso, surgiu o movimento _Cypherpunk_, um grupo de programadores e ativistas que defendia o uso da criptografia e de códigos de código aberto para garantir a privacidade das pessoas.

A aula termina apresentando o _Hashcash_, um sistema criado em 1997 para combater _spam_ de e-mails, e introduz os primeiros sinais da crise financeira (Crise do Subprime) que culminaria no cenário perfeito para a criação do Bitcoin anos depois.

## Conceitos principais

- **Criptografia de Chaves Públicas (1976)**
    
    - **O que é:** Um sistema matemático que usa duas chaves: uma pública (que todos podem ver) e uma privada (que só o dono conhece) para trancar e destrancar informações.
        
    - **Por que é importante:** É a base da segurança digital moderna. Sem ela, qualquer pessoa poderia interceptar e ler dados na internet.
        
    - **Quando é utilizado:** Em acessos a sites seguros (HTTPS), assinaturas digitais e transferências de criptomoedas.
        
    - **Aplicações práticas:** Ao auditar o acesso a uma base de dados na sua rotina, as chaves criptográficas garantem que apenas utilizadores autorizados visualizaram ou alteraram aquelas informações.
        
- **Dinheiro Eletrônico Centralizado (eCash, DigiCash, e-gold)**
    
    - **O que é:** As primeiras tentativas de criar dinheiro virtual antes do Bitcoin.
        
    - **Por que é importante:** O fracasso desses projetos provou que, se houver um servidor central ou um CEO no controle, o projeto pode ser encerrado por governos ou falir.
        
    - **Quando é utilizado:** Serve como estudo de caso de arquitetura de software sobre os riscos de um ponto único de falha (_Single Point of Failure_).
        
- **Manifesto Cypherpunk (1993)**
    
    - **O que é:** Um documento e movimento social de programadores que defendiam que a privacidade é um direito fundamental e deve ser protegida por código, não por leis.
        
    - **Por que é importante:** Eles acreditavam no poder do _software_ livre e de código aberto (semelhante à filosofia que mantém sistemas operacionais baseados em Linux vivos e seguros hoje) para construir sistemas transparentes e descentralizados.
        
- **Hashcash (1997)**
    
    - **O que é:** Um algoritmo criado por Adam Back que exigia que o computador gastasse um pouco de energia (processamento) antes de enviar um e-mail.
        
    - **Por que é importante:** Serviu de inspiração direta para o mecanismo de consenso do Bitcoin (o _Proof of Work_ ou Prova de Trabalho).
        
    - **Quando é utilizado:** Para evitar ataques de _spam_ ou sobrecarga em redes.
        

## Como isso funciona na prática

Na Engenharia de Dados e no treinamento de modelos de _Machine Learning_, lidamos o tempo todo com grandes volumes de dados. Antes de um modelo de Inteligência Artificial processar dados financeiros ou informações de clientes, esses dados precisam de uma arquitetura segura.

A **criptografia de chaves públicas** é o que garante que o _pipeline_ de dados não seja interceptado no meio do caminho. Além disso, o conceito de descentralização trazido pelos _Cypherpunks_ é muito útil na auditoria de dados: em vez de confiar cegamente que o administrador do banco de dados não alterou os registos, sistemas descentralizados (e posteriormente o Blockchain) utilizam a criptografia para criar rastros de auditoria imutáveis e matematicamente comprováveis.

## Exemplos

- **O problema do eCash e e-gold:** Imagine que você desenvolveu um excelente sistema de gestão de dados financeiros, mas todo o banco de dados está num único servidor na sua casa. Se a energia cair, ou se a polícia apreender o servidor, o sistema inteiro morre. Foi isso que aconteceu com as primeiras moedas digitais. A arquitetura de _software_ estava errada para o propósito que queriam atingir.
    
- **A lógica do Hashcash:** Pense no _Hashcash_ como um pedágio de esforço computacional. Para enviar 1 e-mail, seu computador leva 1 segundo resolvendo um problema matemático. Para você, é imperceptível. Mas para um _spammer_ que quer enviar 1 milhão de e-mails, o computador dele demoraria dias processando isso, tornando o ataque inviável financeiramente.
    

## Relação com outros assuntos

- **Conhecimentos anteriores úteis:** O problema da "Pirâmide de Poder" da Aula 1. Esta aula 2 mostra como programadores tentaram (e inicialmente falharam) resolver aquele exato problema de centralização através do _software_.
    
- **O que estudar depois:** O mecanismo de _Proof of Work_ (Prova de Trabalho). Entender o _Hashcash_ agora vai tornar muito mais fácil entender como os mineradores de Bitcoin validam as transações.
    

## Principais aprendizados

- A tecnologia Blockchain é o resultado de uma evolução de mais de 40 anos em criptografia, não uma invenção repentina.
    
- Sistemas financeiros centralizados, mesmo que digitais, são vulneráveis porque possuem um ponto único de falha.
    
- O movimento _Cypherpunk_ forneceu a base ideológica (privacidade e código aberto) para a criação das criptomoedas.
    
- O _Hashcash_ introduziu a ideia de "custo computacional" para validar operações matemáticas na rede, o que inspirou a mineração de criptomoedas.
    
- A semente da crise de 2008 começou a ser plantada no final dos anos 90, com a crise do _Subprime_.
    

## Pontos de atenção

- **Armadilha comum:** Não confunda as primeiras moedas digitais (como o eCash) com criptomoedas. O eCash era apenas dinheiro digital tradicional, criptografado, mas totalmente controlado por uma empresa. O Bitcoin foi a primeira criptomoeda real por ser descentralizado.
    
- **Detalhe importante:** O _Hashcash_ não foi feito para ser dinheiro, foi feito apenas para limitar o envio de e-mails em massa. O brilhantismo de Satoshi Nakamoto (criador do Bitcoin) foi pegar nessa tecnologia anti-spam e transformá-la numa forma de emitir moedas virtuais de forma escassa.
    

## Resumo em poucas linhas

A aula traça uma jornada tecnológica das décadas de 70 a 90, mostrando as peças do quebra-cabeça que formaram o Blockchain. Iniciando com a invenção da Criptografia de Chaves Públicas, passando pelas tentativas frustradas de criar moedas digitais centralizadas (eCash, e-gold) e chegando à popularização da internet. O professor destaca o movimento _Cypherpunk_, que lutava por privacidade através de código aberto, e a invenção do _Hashcash_, um sistema anti-spam que exigia esforço computacional. Tudo isso, somado aos primeiros sinais da crise económica de 1998, preparou o cenário tecnológico e social ideal para o nascimento de uma rede financeira verdadeiramente descentralizada.

## Flashcards

**Pergunta** O que Diffie e Hellman introduziram em 1976 que mudou a segurança digital? **Resposta** A Criptografia de Chaves Públicas, que utiliza um par de chaves (pública e privada) para comunicação segura.

**Pergunta** Por que as primeiras tentativas de dinheiro eletrônico, como o eCash e o e-gold, fracassaram? **Resposta** Porque eram arquiteturas de sistemas centralizados, dependendo de uma única empresa ou servidor, criando um ponto único de falha.

**Pergunta** O que defendia o Manifesto Cypherpunk? **Resposta** Defendia que a privacidade digital é um direito fundamental e deve ser garantida ativamente através de criptografia e _software_ de código aberto.

**Pergunta** O que é o Hashcash (1997) e qual era o seu objetivo original? **Resposta** É um protocolo que exigia um pequeno esforço computacional antes de uma ação, criado originalmente para combater ataques de _spam_ por e-mail.

**Pergunta** Qual foi a principal contribuição do Hashcash para a tecnologia Blockchain? **Resposta** Ele serviu de inspiração direta para o mecanismo de consenso do Bitcoin, conhecido como _Proof of Work_ (Prova de Trabalho).

## Palavras-chave

- Criptografia de Chaves Públicas
    
- eCash e e-gold
    
- Centralização
    
- Manifesto Cypherpunk
    
- Código Aberto (Open Source)
    
- Hashcash
    
- Crise do Subprime
    

## Próximos passos

1. **A Crise de 2008 e Satoshi Nakamoto:** A próxima etapa lógica é estudar a aula 3 que conectará a crise financeira global ao lançamento do _Whitepaper_ do Bitcoin em 2008.
    
2. **Conceito de Hashing e SHA-256:** Entenda de forma básica (sem matemática profunda, apenas a lógica de _software_) o que é uma função _Hash_. Isso fará você dominar facilmente a engenharia por trás dos blocos de dados.
    
3. **Mecanismos de Consenso:** Pesquisar as diferenças superficiais entre sistemas descentralizados e distribuídos. Isso solidificará sua base de arquitetura de _software_ voltada a dados.