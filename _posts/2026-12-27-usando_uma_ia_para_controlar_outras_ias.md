---
layout: post
title: "Estou usando uma IA para controlar outras IAs. E está funcionando"
date: 2026-12-27 13:30:00 -0300
categories: ia
---

Eu sei que a IA está roubando meus dados. Meus arquivos, conversas, pesquisas e sabe-se lá mais o quê. Isso é uma merda.

Mas aparentemente não consigo evitar dar uma chance e testar até onde isso vai. rsrsrs

No [post anterior](https://vczb.github.io/ia/2026/12/16/sobre_uso_de_ia_neste_blog.html) avisei que ia começar a usar IA neste blog. Então aqui vai o primeiro experimento de verdade: estou usando o Muse, meu agente pessoal, que batizei de **Bytes**, para orquestrar outras IAs: Claude, ChatGPT e Gemini Nano Banana.

A ideia é simples. Em vez de uma IA só tentar fazer tudo, o Bytes delega para a ferramenta certa, recebe o resultado, confere, salva e organiza.

E quem aprova o que vai ao ar continuo sendo eu. Não quero IA publicando qualquer coisa no meu nome sem passar pelos meus olhos primeiro.

## Quem faz o quê

O Bytes é quem tem o contexto. Memória do que estou fazendo, acesso ao navegador, arquivos, GitHub, Instagram, agenda e um sistema de aprovações.

Ele não precisa fazer tudo sozinho, ele coordena:

**Claude:** ideias criativas de posts, pesquisa de concorrentes, texto longo e análise. Quando o trabalho é desenvolver alguma coisa com calma, é para ele que o Bytes manda.

**ChatGPT:** segunda opinião, rascunhos e tarefas agendadas. Inclusive este post começou como um rascunho dele. Também tenho uma tarefa de prospecção de pequenos negócios rodando nele a cada 3 dias.

**Gemini Nano Banana:** a parte visual. Imagem fotorrealista com texto em português renderizado certo é o que ele faz melhor que os outros, pelo menos nos meus testes.

**Muse/Bytes:** escolhe a ferramenta, manda as instruções, confere o resultado, salva em arquivo, agenda e prepara a publicação. E lembra do contexto entre uma tarefa e outra, para eu não ter que explicar tudo de novo a cada conversa.

Basicamente uma equipe de ferramentas especializadas, com um agente organizando a bagunça.

## O truque para copiar imagem do Gemini

Essa merece um tópico próprio, porque apanhamos um pouco até descobrir.

Quando um agente está operando o navegador e clica no botão de download dentro do Gemini, ele diz que baixou... mas não chega arquivo nenhum. Maravilha.

O caminho que funciona é outro:

1. Gerar a imagem no Gemini.
2. Criar o link de compartilhamento da imagem.
3. Abrir esse link.
4. Clicar em "Expand image".
5. Pegar a URL direta da imagem, aquela que começa com `lh3.googleusercontent.com`.
6. Baixar o arquivo por essa URL, na hora, porque ela pode expirar.

No teste saiu uma imagem 1024x1024. Boa para Instagram, não espere qualidade de impressão.

Um cuidado: link de compartilhamento é público para quem tiver o link. Então não é para sair criando link de qualquer imagem ou conteúdo privado sem pensar.

Isso virou uma "skill" do Bytes, um passo a passo salvo que ele lê antes de gerar imagem. Assim não precisamos redescobrir o truque toda vez.

## Por que não usar uma IA só?

**Tokens e cotas.** Cada ferramenta tem sua própria cota, inclusive nos planos gratuitos. Não queimo o contexto nem o limite do agente principal com uma pesquisa enorme ou gerando imagem. Ele delega, recebe o resultado resumido e revisado, e continua de onde parou.

**Trabalho em paralelo.** Dá para deixar tarefas rodando em horários alternados. A prospecção de leads, por exemplo, roda no Gemini num dia, no ChatGPT no outro e no próprio Muse no seguinte. Depois o Bytes junta tudo numa planilha só, sem repetir lead.

**Hard skill de cada uma.** Cada IA é melhor numa coisa. Forçar uma só a fazer texto, pesquisa e imagem é pedir para ela fazer pelo menos duas dessas mal.

**Segunda opinião de verdade.** Um modelo revisando o trabalho do outro pega erro que o primeiro não viu. Não quer dizer que o segundo esteja certo, mas pelo menos são duas perspectivas, e eu decido.

## Nem tudo são flores

São várias contas, vários serviços e vários lugares guardando meus dados. Justamente o problema do começo do post.

Também é mais coisa para dar errado: ferramenta que falha, navegador que trava, cota que acaba no meio da tarefa, automação que entende errado.

E duas IAs podem errar juntas, com bastante convicção. Por isso continuo revisando tudo antes de publicar. Não quero automatizar a ponto de precisar de outra IA para descobrir o que a primeira publicou no meu nome. rsrsrs

## Vale a pena?

Por enquanto, sim.

O interessante não é ter várias IAs, é não precisar ficar copiando e colando entre janelas. O Bytes sabe o contexto, escolhe quem executa cada parte e reúne o resultado.

Para quem quiser testar algo parecido, deixei as skills que uso para o Muse operar o ChatGPT, o Claude e o Gemini para download aqui: [baixar as skills](https://github.com/vczb/vczb.github.io/tree/main/assets/downloads/muse-multi-agent-skills). São versões limpas, sem e-mail nem dado de conta, é só adaptar para as suas.

Transparência, como prometido: este post foi rascunhado pelo ChatGPT e refinado pelo Muse/Bytes. A ideia, a revisão e a aprovação são minhas.

Vlw
