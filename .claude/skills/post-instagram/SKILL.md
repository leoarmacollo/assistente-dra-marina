---
name: post-instagram
description: Gera posts estáticos de Instagram para a Dra. Marina Costa (cirurgiã-dentista), com a frase da imagem e a legenda, a partir de notícias e assuntos em alta pesquisados na internet. Use sempre que o usuário pedir para gerar, criar ou escrever um post, uma legenda, uma arte ou conteúdo para o Instagram neste projeto, mesmo que ele não cite a Dra. Marina, a skill ou o tema (ex. "gera um post", "faz mais um", "preciso de conteúdo para hoje"). Use também para ajustar um post já gerado.
---

# Post estático de Instagram da Dra. Marina

Cada post liga um assunto que as pessoas já estão comentando a algo que o consultório faz. A entrega é texto: a frase que vai na imagem e a legenda.

## 1. Ler o contexto

Leia, na raiz do projeto, antes de escrever:

- `dra-marina-costa.md`: serviços, público, horário e forma de atendimento. É a única fonte de fatos sobre a Dra. Marina. Se uma informação não está lá, não a invente.
- `CLAUDE.md.md` (ou `CLAUDE.md`, se tiver sido renomeado): regras obrigatórias do projeto. Leia sempre, porque com o nome atual ele pode não ser carregado sozinho.

## 2. Pesquisar o que está em alta

Pesquise na web a cada post, mesmo que o usuário já tenha dado o tema. Nesse caso, procure o gancho atual dentro dele. Não use tendências de memória, porque elas envelhecem rápido.

Faça 2 ou 3 buscas na mesma rodada, com o mês e o ano atuais, cobrindo:

- notícias e assuntos em alta no Brasil;
- tendências do Instagram, datas e cultura do momento;
- novidades sobre saúde bucal e estética dental.

Se os resultados vierem fracos ou antigos, refine a busca em vez de aceitar o primeiro. Confirme a data da fonte antes de tratar algo como atual.

## 3. Escolher o gancho

Escolha um só assunto, que:

- seja conhecido por adultos de 25 a 55 anos de uma cidade do interior;
- se ligue ao sorriso, à saúde bucal ou a um serviço do consultório sem forçar. Se a ligação precisa de explicação, troque de assunto;
- não repita o tema dos posts já feitos na conversa.

Evite política, tragédias, crimes, polêmicas e doença de famosos: associam o consultório a algo negativo. Não sugira que uma marca ou pessoa famosa apoia a Dra. Marina.

Decida e entregue o post pronto, sem pedir que o usuário escolha entre opções, a menos que ele peça opções.

## 4. Escrever

**Texto da imagem**

Uma única frase curta, de até umas 12 palavras, que dê para ler de relance no feed. Sem título, subtítulo, linha de apoio, lista ou assinatura. Ela deve abrir uma curiosidade que a legenda resolve.

**Legenda**

- Comece continuando a frase da imagem, como se fosse a segunda metade do pensamento. Não repita a frase.
- Desenvolva em 2 a 4 parágrafos curtos, ligando o assunto em alta ao cuidado com o sorriso.
- Termine com um CTA para **tocar no link da bio**. É o único CTA: não liste telefone, Google ou direct, para não dividir a atenção.
- Depois do CTA, assine com nome, profissão e CRO. Use o CRO que estiver nos arquivos do projeto; se não houver, deixe `CRO-__ _____` para preencher.
- Não use hashtags.

**Tom:** acolhedor, calmo e próximo, em português do Brasil simples, como uma conversa no consultório. Não culpe nem assuste quem está há tempos sem ir ao dentista. Evite jargão e frases de propaganda.

## 5. Reescrever com a skill humanizer

O texto da etapa 4 é um rascunho. Antes de entregar, chame a skill `humanizer` (a local do projeto, não `humanizer:humanizer`, que é uma versão antiga) e reescreva a frase da imagem e a legenda seguindo os padrões dela. Faça isso em todo post, mesmo que o rascunho já pareça natural.

- Use o modo embutido ("embedded mode") dela: só o texto final segue adiante. Não mostre ao usuário o rascunho nem a lista de padrões encontrados.
- Os exemplos dela são em inglês. Procure o equivalente em português: "não é só X, é Y", frase de efeito fechando parágrafo, trio de itens só pelo ritmo, travessão, "mais do que", "vai além de", "é sobre", "a verdade é que", "e o melhor?".
- A reescrita muda o jeito de dizer, não o formato. Continuam valendo as regras da etapa 4: frase única e curta na imagem, legenda que continua essa frase, CTA único do link da bio, assinatura e tom.
- Se faltar um detalhe concreto, use só o que está em `dra-marina-costa.md` ou na fonte da pesquisa. Senão, escreva uma frase mais simples. Não invente casos de pacientes, opiniões ou falas da Dra. Marina.

## 6. Conferir as regras

Esta etapa vem depois da reescrita porque mudar as frases pode criar uma promessa que não existia no rascunho. Releia o post com as regras do projeto em mãos. Hoje elas proíbem:

- prometer resultado (cuidado com as formas indiretas, como "conquiste o sorriso perfeito" ou "fique sem dor");
- garantir prazo de tratamento ("em uma sessão", "antes do Natal");
- usar "o melhor" ou "número um da região";
- citar preço, o que inclui desconto, "grátis" e "a partir de".

Se o arquivo de regras tiver mudado, vale o arquivo. Ao falar de tratamento, apresente a avaliação completa como primeiro passo, porque é assim que o consultório funciona.

## Formato da entrega

Entregue na própria conversa, só com isto:

```
**Texto da imagem**

> [frase curta]

**Legenda**

[legenda, com o CTA do link da bio e a assinatura]

---

Gancho: [assunto em alta, em uma linha, com link da fonte]
```

A linha do gancho é para o usuário conferir a origem e não faz parte do post. Se faltar o CRO, avise ali, em uma frase.

## Exemplo

Serve de referência para o tom e para a ligação entre imagem e legenda. Não reaproveite o tema nem as frases.

**Texto da imagem**

> Seu sorriso apareceu em todas as fotos de 2026.

**Legenda**

Mas será que ele apareceu no dentista?

Dezembro é mês de retrospectiva, e a consulta que você foi adiando desde março não aparece em nenhuma delas.

Se foi o seu caso, dá para retomar com uma avaliação completa. A Dra. Marina conversa com você sobre o que incomoda e o que você espera, e depois faz o exame clínico. Com isso ela monta um plano de tratamento para o seu caso. A consulta é feita com calma, então pode levar suas dúvidas.

Toque no link da bio e agende a sua avaliação.

Dra. Marina Costa, cirurgiã-dentista
CRO-__ _____

## Quando o usuário der feedback

Refaça o post atual e passe o texto novo pelas etapas 5 e 6. Se o usuário ditar uma frase, mantenha as palavras dele. Se o feedback valer para os próximos ("sempre", "nunca", "a partir de agora"), atualize também este arquivo e avise que atualizou.
