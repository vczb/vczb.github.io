---
layout: post
title: "Soberania digital é uma pilha, não um aplicativo"
date: 2027-01-01 10:00:00 -0300
categories: ia
---

Desde 1984, boa parte da computação gira em torno da mesma ideia: manipulação direta. Você vê o arquivo, arrasta, clica, pinça. Tudo o que dá para fazer está ali na tela, sem precisar decorar comando nenhum. É uma das melhores ideias da história das interfaces — e funcionou tão bem que a gente nem pensa mais nela.

O problema é que manipulação direta escala mal. Quando a ferramenta cresce — um editor de vídeo com camadas e efeitos, um banco de dados com dezenas de painéis — a tela deixa de ser uma mesa e vira um labirinto de menus. É nesse ponto que a conversa está mudando: em vez de clicar em cada botão, você descreve o que quer e delega para um agente de IA.

Delegar é ótimo. Mas, se o agente vira a interface principal de tudo, aparece uma pergunta que costuma ficar de fora: quem executa o quê, onde e com quais dados? No [post em que contei sobre o Bytes](https://vczb.github.io/ia/2026/12/27/usando_uma_ia_para_controlar_outras_ias.html), falei que uso uma IA para orquestrar outras. Continuo achando o ganho de produtividade real. Só que, quanto mais isso entra no dia a dia, mais claro fica que soberania digital não é decidir entre "usar IA" ou "não usar IA". É decidir quais camadas da pilha eu controlo e quais eu terceirizo.

## A pilha que o agente esconde

Soberania digital não é um aplicativo que se instala. É uma pilha: hardware, sistema operacional, formato dos dados, runtime, modelo, interface e, no fim, regulação. Cada camada pode ser sua, alugada ou compartilhada. O problema é que a camada de cima esconde as de baixo — e um agente de IA esconde muito bem.

Quando eu digito "organize esses arquivos" ou "responda esse e-mail", eu não vejo o modelo que está rodando, o servidor que processa o pedido, o formato em que os dados ficam guardados, nem o que acontece com o histórico depois. Isso não é necessariamente ruim: abstração é justamente o que faz a computação funcionar. Mas abstração sem opção de descer a escada é dependência.

## Hardware: o celular velho que ainda tem valor

Um exercício que tenho feito é olhar para o hardware que já está na gaveta antes de comprar mais alguma coisa. Em vez de montar um mini PC novo, comecei a reaproveitar um celular Android antigo — 3 GB de RAM, 64 GB de armazenamento — como laboratório de serviços locais. Termux, F-Droid, OpenSSH via Termux, KDE Connect e ADB rodando a partir do Linux já dão bastante espaço para experimentar: compartilhar arquivos na rede local, sincronizar clipboard, testar automações, rodar algum serviço pequeno e usar USB OTG para periféricos.

Não é sobre transformar um celular antigo em servidor de produção. É sobre lembrar que eu já tenho capacidade de computação em casa, mesmo quando o mercado me convence de que preciso de mais um aparelho ou de mais uma assinatura de nuvem.

Aqui vale um cuidado importante: aparelho antigo costuma ser aparelho sem atualização de segurança. Não é uma boa ideia expor esse tipo de serviço diretamente na internet, abrir porta no roteador ou guardar dados sensíveis nele. O uso faz mais sentido em rede local, atrás de uma VPN se precisar sair de casa, com chaves SSH em vez de senha. Se o negócio for para valer, o caminho é sistema operacional atualizado ou um dispositivo com suporte. Soberania sem manutenção vira só um problema novo.

## Formato importa mais do que o nome do runtime

Outro lugar onde a dependência é bem menos óbvia é o formato dos modelos. O [Ollama](https://ollama.com) é muito conveniente: instala, baixa o modelo, roda. Por baixo, ele guarda tudo em `~/.ollama/models`, com blobs endereçados por hash e manifests. Ou seja, o arquivo do modelo não fica com um nome bonito de `qwen3.5.gguf`; fica misturado no meio de uma estrutura interna.

Dá para inspecionar isso:

```bash
ollama show <modelo> --modelfile
```

O caminho que aparece no `FROM` aponta para um blob. Se esse blob for um GGUF, ele pode ser copiado para uma pasta separada, tipo `~/models/`, e usado pelo [llama.cpp](https://github.com/ggml-org/llama.cpp). A diferença é conceitual, mas ajuda muito: o Ollama é uma camada de runtime e empacotamento; o GGUF é o formato do modelo em si. Um modelo do Ollama carrega pesos, metadados, template, parâmetros e configuração; o GGUF é o arquivo que dá para levar de um runtime para outro.

Guardar os GGUF originais em um diretório dedicado tem duas vantagens imediatas. A primeira é não manter várias cópias de arquivos que pesam vários GB. A segunda é não ficar preso a um runtime só porque o modelo "mora dentro dele". Se amanhã eu quiser rodar o mesmo modelo no `llama.cpp`, no Ollama ou em outra ferramenta, o arquivo está ali. É a diferença entre guardar o PDF e depender só da nuvem do leitor.

## Rodar local é uma escolha com custo — e dá para medir

Ter o modelo em casa não resolve tudo; falta executar. O `llama.cpp` roda GGUF e consegue fazer offload de camadas para a GPU com `-ngl`. Se o modelo não cabe inteiro na VRAM, ainda dá para usar inferência híbrida entre CPU e GPU. E o `llama-server` sobe uma API compatível com a do OpenAI na própria máquina:

```bash
./llama-server -m ~/models/modelo.gguf -ngl 99 --port 8080
```

Isso é interessante porque ferramentas que já falam o formato da API do OpenAI podem apontar para essa API local em vez de para a nuvem. A interoperabilidade vira uma forma de autonomia: eu troco o backend sem reescrever o cliente.

Mas não existe almoço grátis. Aumentar o contexto consome mais memória. Um modelo maior pode ficar lento ou simplesmente não caber. E "rodar local" não é sinônimo de rápido: com quantização, GPU e versões diferentes do `llama.cpp`, o desempenho muda bastante. Por isso vale medir com o `llama-bench` em vez de confiar na sensação. O benchmark separa processamento do prompt (`pp`) e geração de tokens (`tg`). Para conversa, o que mais pesa normalmente é a geração; para RAG e contextos longos, o processamento do prompt vira o gargalo. Salvar um resultado de referência e comparar depois é a diferença entre escolher com dados e escolher no chute.

Local, nesse contexto, não é uma bandeira ideológica. É uma opção concreta para tarefas em que privacidade, custo previsível, disponibilidade offline ou controle do formato importam. Para outras tarefas, a nuvem continua fazendo mais sentido. O problema é não ter escolha.

## A interface também é uma decisão política

Voltando ao começo: a passagem da manipulação direta para agentes não é só uma mudança de UX. Ela mexe com poder. Quando o agente entende o pedido e age em seu nome, ele precisa de contexto: arquivos, conversas, talvez o navegador, credenciais e histórico. Quanto mais natural fica dizer "faz isso para mim", mais opaca fica a execução.

E aqui a discussão de ética em IA deixa de ser acadêmica. Algoritmos não são neutros: eles refletem os dados com que foram treinados, os critérios de otimização escolhidos e as finalidades de quem os construiu. Sistemas de recomendação moldam o que você vê; modelos usados em recrutamento, crédito e avaliação de desempenho podem reproduzir preconceitos e criar injustiças sistemáticas, principalmente quando não há supervisão humana adequada.

Se o agente erra, quem responde? Se ele não deixa rastro, como auditar? Transparência, auditabilidade, explicabilidade e responsabilização não são palavras bonitas para relatório de compliance; são condições para usar esses sistemas sem virar refém deles. Legislações de proteção de dados ajudam a estabelecer o piso, mas compliance não é soberania. Cumprir a lei é o mínimo; saber onde os dados rodam, quem tem acesso e como sair ainda é por minha conta.

## Não precisa ser tudo ou nada

Não acho que o caminho seja jogar tudo fora e rodar a vida inteira em um celular velho no armário. Eu continuo usando serviços de IA na nuvem, e provavelmente vou continuar. A diferença é tentar fazer isso de forma deliberada: escolher quais camadas eu quero controlar e quais estou disposto a alugar.

Na prática, isso vira decisões pequenas. Se a preocupação é dado sensível, vale manter um modelo local para as tarefas simples e usar a nuvem só quando precisar de mais capacidade. Se a preocupação é lock-in, vale guardar os arquivos em formatos abertos e testar outro runtime de vez em quando. Se a preocupação é a interface, vale preferir ferramentas que exponham logs, permitam aprovar ações e deixem trocar o backend. Se a preocupação é o hardware, às vezes a resposta está na gaveta mesmo.

Soberania digital não é um produto que se instala nem um selo de pureza. É uma pilha que a gente aprende a enxergar — e, quando possível, escolher. No fim, a pergunta não é só "essa IA é boa?", mas também "de quem é a pilha que está rodando embaixo dela?".

Transparência: este post foi gerado com ajuda de IA a partir das minhas notas, como parte do experimento que contei no [post sobre uso de IA neste blog](https://vczb.github.io/ia/2026/12/16/sobre_uso_de_ia_neste_blog.html).

Obrigado pela presença
