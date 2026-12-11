# Fila de temas do blog (para a rotina automática)

> **Pausada desde 14/09/2026.** A rotina agora trabalha pela `docs/blog-refresh-queue.md` e não puxa tema daqui. Os temas abaixo são todos hipótese sem busca medida; só voltam a sair se uma leitura do Search Console apontar demanda pra eles.

O agente pega o **primeiro tema ainda não publicado** (confere no `docs/blog-index.md`), escreve o post seguindo o `docs/blog-writing-guide.md`, e **remove o tema desta fila** depois de publicar. Se a fila esvaziar, publicar nada e reportar "fila vazia — precisa de temas novos" (dá pra tirar novos temas das dúvidas reais em `../Marketing-Notifiquei/conteudo/duvidas-clientes/lista.md` se o repo tiver acesso, senão só avisar).

Use SÓ os fatos de cada tema. **Capa não se escolhe mais**: ela é gerada no build a partir do título e da categoria (ver `src/lib/og-image.ts`).

## Ordem da fila (leia antes de pegar tema)

Os temas **[demanda confirmada]** vêm de consulta real no Search Console (`docs/seo/search-console-2026-09.md`) e saem **sempre primeiro**, na ordem em que estão. Cada um traz uma `Consulta-alvo`, que precisa aparecer literal no `title` do post.

Só depois deles entram os Temas 5 em diante, que são hipótese de pauta sem busca medida. Contexto que justifica a ordem: na leitura de 14/09, dos 48 posts no ar, 23 nunca tiveram uma impressão, e os que somem são justamente os de documentação de funcionalidade. Hoje a fila não tem nenhum tema [demanda confirmada]: tudo abaixo é hipótese.

---

## Tema 17 — Produto de entrada mais upsell pelo direct: como montar o fluxo

**Slug:** produto-de-entrada-e-upsell-pelo-direct-do-instagram
**Categoria:** Estratégia

**Fatos travados:**
- Um produto de entrada com preço mais baixo atrai mais compradores e qualifica quem tem perfil de compra
- Após a compra confirmada via webhook ou integração com checkout, o Notifiquei pode disparar um DM automático com a oferta de upsell
- A integração com Kiwify, Hotmart, Cakto e Greenn permite saber quando a compra é confirmada e acionar o fluxo certo
- Etiquetas "comprador" separam quem já comprou de quem ainda está em consideração, evitando oferta duplicada
- O upsell pelo direct chega num momento em que o relacionamento já está aquecido pela compra recente

**Ângulo:** Mostrar um exemplo concreto de funil entrada mais upsell no direct, com os fluxos e a integração necessária para saber quem comprou.

---

## Tema 18 — Como tratar objeções pelo direct sem precisar de vendedor humano

**Slug:** tratar-objecoes-pelo-direct-do-instagram
**Categoria:** Copywriting

**Fatos travados:**
- As objeções mais comuns no direct são: preço, tempo ("vou pensar"), dúvida se funciona para o meu caso, e falta de urgência
- O agente de IA do Notifiquei pode ser configurado com respostas para cada objeção na base de conhecimento
- Quando a objeção é complexa ou emocional, a IA pode pausar e encaminhar para o atendimento humano
- Botões de atalho podem apresentar as objeções mais comuns para o lead clicar, e cada botão dispara um fluxo de resposta específico
- A IA tem memória da conversa e não repete informações que já foram passadas ao lead

**Ângulo:** Mapear as 5 objeções mais comuns no direct e mostrar como configurar respostas automáticas para cada uma, com exemplos de texto.

---

## Tema 19 — Quanto tempo leva para ter resultado com automação no Instagram?

**Slug:** quanto-tempo-leva-resultado-automacao-instagram
**Categoria:** Estratégia

**Fatos travados:**
- A automação de DM aumenta a velocidade de resposta imediatamente após a ativação; não existe período de aprendizado da ferramenta
- O impacto em vendas depende do volume de comentários e DMs que o perfil já recebe
- Contas com pouco engajamento sentirão menos diferença imediata; a automação responde mais rápido ao que já existe, mas não cria tráfego
- Perfis com alto volume de comentários por post tendem a ver impacto rápido nas primeiras semanas
- Otimização dos fluxos (ajustar texto, sequência e botões) é contínua e melhora os resultados ao longo do tempo

**Ângulo:** Calibrar as expectativas com um cronograma realista por tipo de conta, separando o que muda imediatamente (velocidade de resposta) do que depende de volume e otimização contínua.

---

## Tema 20 — Como capturar leads de tráfego pago direto no direct do Instagram

**Slug:** capturar-leads-de-trafego-pago-no-direct
**Categoria:** Tráfego Pago

**Fatos travados:**
- Anúncios no Instagram podem ter como destino o direct (objetivo "mensagens") ao invés de uma landing page
- Quando o usuário clica em "Enviar mensagem" no anúncio, abre uma conversa no direct que o Notifiquei pode automatizar
- Esse fluxo elimina a landing page entre o clique no anúncio e a conversa com a marca
- O lead capturado no direct pode ser etiquetado e receber follow-up automático dentro da janela de 7 dias da API da Meta
- A conversa iniciada por anúncio funciona da mesma forma que qualquer outra conversa no direct para fins de automação

**Ângulo:** Mostrar como configurar um anúncio de tráfego pago com destino direct e o fluxo automático que recebe esse lead, incluindo qualificação e follow-up.

---

## Tema 21 — A IA respondeu errado: como ajustar a base de conhecimento

**Slug:** ajustar-base-de-conhecimento-do-agente-de-ia
**Categoria:** Estratégia

**Fatos travados:**
- O agente de IA do Notifiquei usa uma base de conhecimento configurada pelo usuário para responder perguntas no direct
- Quando a IA responde algo incorreto, o motivo mais comum é que a informação está ausente ou ambígua na base de conhecimento
- Ajustar a base significa: identificar a pergunta que gerou o erro, revisar como a informação está descrita, e complementar com a resposta correta de forma clara
- A IA pode ser configurada para não responder sobre tópicos fora do escopo e encaminhar para humano quando não sabe
- O treino automático a partir do tom dos próprios comentários do usuário é uma funcionalidade prevista para etapas futuras; por ora o treino é manual via base de conhecimento
- Testar a IA com perguntas reais de clientes antes de ativar reduz erros nos primeiros dias

**Ângulo:** Guia prático de como diagnosticar erros do agente de IA e corrigir a base de conhecimento de forma eficiente, com exemplos de como a mesma informação pode ser descrita de jeitos que a IA entende melhor ou pior.

---

## Tema 22 — Bot vs API oficial da Meta: a diferença que seu cliente precisa entender

**Slug:** diferenca-entre-bot-e-api-oficial-meta-instagram
**Categoria:** Estratégia

**Fatos travados:**
- "Bot" no sentido popular é uma ferramenta não-oficial que automatiza o Instagram simulando comportamento humano (curtidas automáticas, DM em massa para estranhos)
- A API oficial da Meta é uma integração autorizada, onde o próprio Instagram fornece as permissões de automação para ferramentas parceiras
- Bots não-oficiais violam os termos de uso do Instagram e podem resultar em restrição ou banimento da conta
- O Notifiquei usa apenas a API oficial da Meta; as automações operam dentro das regras da plataforma
- A API oficial tem limites de volume (ex: número de DMs por hora) justamente porque respeita os parâmetros definidos pela Meta
- Contas que usam a API oficial não correm risco de banimento pela automação em si, desde que o conteúdo das mensagens também siga as políticas da Meta

**Ângulo:** Explicar de forma clara a diferença entre as duas abordagens, por que ela importa para a segurança da conta, e o que significa na prática para quem está escolhendo uma ferramenta.

---

## Tema 23 — Quais métricas monitorar na automação do Instagram

**Slug:** metricas-de-automacao-no-instagram
**Categoria:** Estratégia

**Fatos travados:**
- As principais métricas de uma automação de DM são: taxa de DMs entregues, taxa de resposta, e quantos leads avançaram para a etapa seguinte do fluxo
- O Notifiquei fornece dados de campanha com envios e respostas
- Taxa de resposta baixa pode indicar: texto pouco atrativo, horário inadequado, mensagem muito longa, ou desalinhamento entre o post que gerou o comentário e a oferta no DM
- A integração com checkout permite rastrear quais leads do direct efetivamente compraram, fechando o ciclo de conversão
- Comparar métricas entre posts diferentes com a mesma automação revela quais fontes de entrada convertem melhor

**Ângulo:** Mostrar quais números monitorar, o que cada um indica sobre saúde da automação, e o que fazer quando um indicador está abaixo do esperado.

---

## Tema 24 — Como organizar várias automações no mesmo perfil sem criar conflito

**Slug:** organizar-multiplas-automacoes-no-instagram
**Categoria:** Estratégia

**Fatos travados:**
- Um perfil pode ter múltiplas automações ativas ao mesmo tempo: automação de comentários em posts diferentes, fluxo de boas-vindas, follow-up
- Conflitos acontecem quando dois fluxos podem ser acionados pelo mesmo gatilho para o mesmo usuário em momentos próximos
- Etiquetas ajudam a condicionar quem recebe qual automação (ex: um contato etiquetado como "já atendido" pode ser excluído do fluxo de boas-vindas)
- Nomear as automações de forma descritiva (ex: "comentario-post-lancamento", "boas-vindas-dm-direto") facilita a gestão quando há muitos fluxos ativos
- Revisar e desativar automações obsoletas evita que fluxos antigos interfiram em campanhas novas

**Ângulo:** Guia de organização e boas práticas para quem já tem vários fluxos ativos, com foco em como usar etiquetas para evitar sobreposição.

---

## Tema 25 — Lançamento perpétuo vs pontual: qual automação usar em cada caso

**Slug:** lancamento-perpetuo-vs-pontual-automacao-instagram
**Categoria:** Estratégia

**Fatos travados:**
- Lançamento pontual tem janela definida (ex: carrinho aberto por 5 dias) com urgência real e pico de interações
- Lançamento perpétuo é sempre vendido; o lead entra no funil a qualquer momento e recebe a sequência no próprio ritmo
- No lançamento pontual, as automações precisam ser desativadas após o fechamento do carrinho para não gerar promessas inválidas
- No perpétuo, os fluxos ficam sempre ativos e precisam ser escritos sem mencionar urgência temporal ("hoje é o último dia")
- O Notifiquei suporta os dois modelos: agendamento de campanhas com horário de início e fim para o pontual, e fluxos sempre ativos para o perpétuo

**Ângulo:** Comparar os dois modelos e mostrar como configurar a automação adequada para cada um, com atenção ao erro de deixar campanha de urgência ativa após o prazo.

---

## Tema 26 — Automação no Instagram para negócios locais (restaurante, salão, clínica)

**Slug:** automacao-no-instagram-para-negocios-locais
**Categoria:** Estratégia

**Fatos travados:**
- Negócios locais recebem no direct perguntas repetitivas: endereço, horário de funcionamento, preço de serviço, disponibilidade de agenda
- Com automação, essas perguntas podem ser respondidas imediatamente, sem depender de atendente disponível
- Botões de atalho no direct funcionam bem para negócios locais: o lead escolhe "quero saber o endereço" ou "quero agendar" e recebe a informação específica
- O agente de IA pode responder perguntas variadas sobre o negócio com base na base de conhecimento configurada
- Uma resposta imediata à pergunta "vocês estão abertos agora?" pode ser o fator decisivo para o cliente ir até o local ou não

**Ângulo:** Mostrar os fluxos mais úteis para negócios locais, com exemplos concretos de restaurantes, salões de beleza e clínicas.

---

## Tema 27 — Como criar uma pergunta qualificadora no direct (e automatizar a resposta)

**Slug:** pergunta-qualificadora-no-direct-do-instagram
**Categoria:** Copywriting

**Fatos travados:**
- A pergunta qualificadora é a mensagem que determina se o lead tem intenção, perfil ou orçamento adequado antes de apresentar a oferta
- No direct, pode ser uma mensagem de texto simples ou um conjunto de botões com opções pré-definidas
- Respostas diferentes dos botões podem acionar fluxos diferentes dependendo da escolha do lead
- A IA do Notifiquei pode interpretar resposta em texto livre e encaminhar para o fluxo correto ou para o atendimento humano
- Leads que não se qualificam podem ser etiquetados e receber uma sequência diferente, ou ser removidos do fluxo de vendas

**Ângulo:** Mostrar exemplos de perguntas qualificadoras eficazes e como configurar as ramificações de fluxo que dependem da resposta, com 3-4 casos práticos por tipo de negócio.

---

## Tema 28 — Como pedir avaliação pelo direct depois da venda (sem forçar)

**Slug:** pedir-avaliacao-pelo-direct-apos-compra
**Categoria:** Copywriting

**Fatos travados:**
- Após a compra confirmada via integração com checkout, o Notifiquei pode disparar um DM automático para o comprador
- O momento certo para pedir avaliação depende do tipo de produto: para entrega imediata (digital), alguns dias após a compra; para entrega física, após o prazo estimado de entrega
- Uma mensagem que pergunta sobre a experiência ("como foi?") tem taxa de resposta maior do que uma que pede diretamente "me dê uma avaliação"
- Avaliações positivas recebidas no direct podem ser usadas como prova social com permissão do cliente
- O fluxo pós-compra pode ser configurado com um atraso de dias após a confirmação da integração com o checkout

**Ângulo:** Mostrar como estruturar um fluxo de pós-venda com DM de acompanhamento e pedido de avaliação no momento certo, com exemplos de texto que geram resposta sem forçar.

---

## Tema 29 — Sequência de aquecimento antes de apresentar a oferta no direct

**Slug:** sequencia-de-aquecimento-antes-da-oferta-no-direct
**Categoria:** Copywriting

**Fatos travados:**
- Apresentar a oferta no primeiro DM reduz a conversão: o lead não tem contexto suficiente para decidir
- Uma sequência de aquecimento entrega valor (dica, resultado, informação relevante) antes de apresentar o preço
- No Notifiquei, é possível configurar fluxos com nó de espera: a primeira mensagem vai na hora, a segunda dias depois, e assim por diante
- A janela de 7 dias da API da Meta limita por quanto tempo a sequência pode acontecer sem nova interação do lead
- Etiquetas ajudam a identificar em qual etapa da sequência cada lead está, para não repetir mensagens já enviadas

**Ângulo:** Mostrar como estruturar uma sequência de 2-3 mensagens que entrega valor antes de apresentar o preço, dentro da janela de 7 dias, com exemplos de cada mensagem.

---

## Tema 30 — Como usar o Notifiquei para vender sem depender de landing page

**Slug:** vender-pelo-direct-sem-landing-page
**Categoria:** Estratégia

**Fatos travados:**
- É possível vender pelo direct sem landing page: o link do checkout vai diretamente na mensagem, após a qualificação do lead
- Esse modelo reduz etapas entre o interesse do lead e o pagamento, o que pode aumentar a conversão em nichos onde o relacionamento é decisivo
- O Notifiquei captura o lead no comentário ou no DM, qualifica com perguntas automáticas e entrega o link de pagamento pelo próprio direct
- A integração com Kiwify, Hotmart, Cakto e Greenn confirma a compra e pode acionar o fluxo pós-venda automaticamente
- Esse modelo é especialmente comum entre vendedores de produtos digitais, infoprodutos e serviços de menor valor que não precisam de página de vendas elaborada

**Ângulo:** Mostrar quando faz sentido vender pelo direct sem landing page, como montar o fluxo do comentário ao link de pagamento, e quais tipos de produto e público se adaptam melhor a esse modelo.

---

# Temas gerados em 11/12/2026 (a fila continua pausada)

Seis temas novos, tirados de duas fontes que os Temas 17 a 30 não usaram: as páginas do site que nasceram depois de setembro (`/ferramentas`, `/modelos`, `/developers`, `/afiliados`) e o export de 03/10/2026 em `docs/seo/dados/`. Nenhum post do blog fala dessas páginas nem linka pra elas hoje.

**O que tem de dado e o que não tem.** O export é de 03/10 e não existe leitura de novembro no repositório. Fora a família do sorteio, o `Consultas.csv` não mostra demanda nova, então só o Tema 31 encosta em consulta medida. Os Temas 32 a 36 são hipótese, com a diferença de que cada um aponta pra uma página real do site. Por isso nenhum leva a marca [demanda confirmada]. A ordem abaixo é da evidência mais forte pra mais fraca.

**Antes de escrever qualquer um:** conferir os fatos na página de origem indicada em cada tema (elas mudam mais que o blog) e colocar um link inline pra essa página no corpo do post.

---

## Tema 31 — Sorteador de comentários do Instagram grátis: como usar

**Slug:** sorteador-de-comentarios-do-instagram-gratis
**Categoria:** Estratégia
**Cluster:** C2 (comentário vira DM), satélite. Pilar: `como-um-comentario-no-instagram-vira-venda`
**Consulta-alvo:** sortear comentários do instagram
**Página de origem:** `/ferramentas/sorteador`

**Evidência:** a família "sortear comentário(s) (do/no) instagram" sem o "como" aparece em 7 variações no `Consultas.csv`, todas entre a posição 39 e 47 (página 4 e 5), servidas pelo post `sorteio-no-instagram-pelos-comentarios`. Esse post explica o sorteio dentro do painel, que é pra quem já é cliente. Quem digita só "sortear comentários" quer a ferramenta, e ela existe em `/ferramentas/sorteador` sem nenhum post apontando pra lá.

**Fatos travados:**
- O sorteador é grátis, roda no navegador, não pede login e não envia nada pra nenhum servidor
- A pessoa cola os comentários ou os @ dos participantes, um por linha
- Dá pra escolher quantos ganhadores e, se quiser, quantos suplentes
- Tem um filtro opcional "só quem comentou a palavra" (ex.: QUERO)
- A opção "contar cada participante só uma vez" já vem marcada, então quem comentou várias vezes entra uma vez só
- O sorteio usa o gerador aleatório criptográfico do navegador (`crypto.getRandomValues`) com embaralhamento Fisher-Yates, então cada participante tem a mesma chance
- A ferramenta não lê os comentários do post sozinha: quem cola a lista é a pessoa. No Notifiquei (painel) a lista de quem comentou a palavra é salva automaticamente e o re-sorteio leva um clique

**Ângulo:** Tutorial curto do sorteador grátis (colar, filtrar pela palavra, tirar repetido, sortear com suplente) e, no fim, a diferença honesta entre colar a lista na mão e ter a lista montada sozinha no painel.

**Cuidado com canibalização:** o title NÃO pode começar com "sorteio de comentários no Instagram" nem "como sortear comentários no Instagram", que são do post que já está no ar. O foco aqui é "sorteador" e "grátis". Linkar pro post do sorteio com a âncora "sorteio de comentários no Instagram" e ganhar um link de volta dele.

---

## Tema 32 — Como calcular a taxa de engajamento no Instagram

**Slug:** como-calcular-taxa-de-engajamento-no-instagram
**Categoria:** Estratégia
**Cluster:** C5 (transformar seguidores em clientes), satélite. Pilar: `transformar-seguidores-em-clientes-no-instagram`
**Consulta-alvo (hipótese, sem busca medida):** como calcular taxa de engajamento no instagram
**Página de origem:** `/ferramentas/calculadora-engajamento`

**Fatos travados:**
- A conta da calculadora é: (curtidas + comentários + salvamentos + compartilhamentos, em média por post) dividido pelo número de seguidores, vezes 100
- Faixas que a calculadora usa: abaixo de 1% é baixo; de 1% a 3,5% é bom, na média do Instagram; de 3,5% a 6% é ótimo, acima da média; de 6% pra cima é excelente
- A calculadora é grátis, roda no navegador e não pede login
- Engajamento alto não é venda: o post `seguidores-que-curtem-mas-nao-compram` já trata disso e deve receber um link lateral

**Ângulo:** Ensinar a conta com um exemplo de números redondos, mostrar as faixas, e virar pra pergunta que importa pra quem vende: o que fazer com o comentário depois que ele chega.

---

## Tema 33 — Link direto pro direct do Instagram: como criar e onde usar

**Slug:** link-direto-para-o-direct-do-instagram
**Categoria:** Estratégia
**Cluster:** C3 (funil de vendas pelo direct), satélite. Pilar: `funil-de-vendas-pelo-direct-do-instagram`
**Consulta-alvo (hipótese, sem busca medida):** link direto pro direct do instagram
**Página de origem:** `/ferramentas/gerador-link-direct`

**Fatos travados:**
- O link tem o formato `https://ig.me/m/<usuario>` e abre uma conversa no direct com o perfil, sem a pessoa precisar procurar o @
- O gerador do Notifiquei cria o link e um QR Code que leva pra mesma conversa; é grátis, roda no navegador e não pede login
- Onde usar o link: bio, stories e anúncios
- Onde usar o QR Code: material impresso, embalagem, vitrine e tela em evento
- Levar gente pro direct só adianta se a resposta vier rápido; quem chega pelo link pode cair num fluxo automático (os modelos "Boas-vindas no primeiro Direct" e "Tira-dúvidas automático no Direct" existem no painel)

**Ângulo:** Mostrar o formato do link, os lugares onde ele rende mais (com um exemplo de embalagem ou balcão com QR) e o que deixar pronto no direct pra quem chega por ele não ficar esperando.

---

## Tema 34 — Modelos prontos de automação pro Instagram: por qual começar

**Slug:** modelos-prontos-de-automacao-para-instagram
**Categoria:** Estratégia
**Cluster:** C1 (automação no Instagram), satélite. Pilar: `automacao-no-instagram-guia`
**Consulta-alvo (hipótese, sem busca medida):** modelos de automação para instagram
**Página de origem:** `/modelos` (dados em `src/data/modelos.ts`; contar os modelos no arquivo antes de citar o número)

**Fatos travados:**
- Em 30/09/2026 o painel tinha 16 modelos prontos, divididos em Vendas, Engajamento, Captar contatos, Agendamento, Atendimento e Uso geral
- Cada modelo começa por um de três gatilhos: comentário no post, resposta ao story ou mensagem no direct
- Exemplos reais de modelo: "Comentou, recebe o link no Direct", "Cupom de desconto no Direct", "Ebook grátis no Direct", "Sorteio: comente para participar", "Agende sua avaliação", "Horário de funcionamento no Direct", "Boas-vindas no primeiro Direct"
- O uso é: escolher o modelo, trocar a palavra e o link, e ligar
- Os modelos ficam dentro do painel do Notifiquei
- Não citar modelo que dependa de etiquetas: o arquivo de dados registra que esses ficaram de fora porque o recurso estava desligado

**Ângulo:** Em vez de listar os 16, casar três ou quatro tipos de negócio (loja, infoproduto, clínica ou salão, negócio local) com o modelo que faz sentido ligar primeiro e o que trocar nele.

---

## Tema 35 — Como criar automação "comenta QUERO" pela API do Notifiquei

**Slug:** criar-automacao-pela-api-do-notifiquei
**Categoria:** Estratégia
**Cluster:** C6 (produto, documentação), satélite. Pilar: `primeiros-passos-no-notifiquei-guia-completo`. Por regra do cluster, não recebe investimento de SEO: é post pra quem já é cliente.
**Página de origem:** `/developers` e `/developers/referencia`

**Fatos travados:**
- A API cria, lista, liga e desliga automações do tipo "comenta QUERO": alguém comenta a palavra no post, recebe uma resposta pública e a mensagem no direct, com botão ou carrossel de produtos
- A API não manda mensagem sozinha. Ela deixa a automação pronta, e quem dispara o envio é o comentário de verdade no Instagram, o que mantém tudo dentro das regras da Meta
- A chave é gerada no painel (tela API), só pelo dono do time, começa com `ntq_live_` e aparece uma vez só. Ela é presa a um time e só enxerga as contas do Instagram daquele time
- Toda chamada leva a chave no cabeçalho `X-API-Key`, para `https://api.notifiquei.com.br`
- Com `"posts": "proximo"` a automação espera o próximo post publicado e se prende a ele sozinha; também existe `"todos"` e lista de posts
- Limites do Instagram: até 3 botões por mensagem, 20 letras por botão, até 10 cards por carrossel de produtos
- Passou da cota de pedidos por minuto, a API devolve 429
- Na tela de chaves existe o botão "Copiar kit pro Claude", que entrega um texto pra colar num Projeto do Claude e criar automação conversando em português
- Existe especificação OpenAPI 3 pra Postman, Insomnia e geradores de SDK
- **Não citar agendamento de posts pela API**: está fora da documentação até ser liberado

**Ângulo:** Pra agência ou loja que publica muito: deixar a automação do próximo post criada por código (ou conversando com o Claude) em vez de montar uma por uma no painel. Um exemplo do começo ao fim, sem virar cópia da referência.

---

## Tema 36 — Programa de afiliados do Notifiquei: como funciona a comissão

**Slug:** programa-de-afiliados-do-notifiquei
**Categoria:** Estratégia
**Cluster:** C6 (produto, documentação), satélite. Pilar: `primeiros-passos-no-notifiquei-guia-completo`
**Página de origem:** `/afiliados` (e `/afiliados/kit`, `/afiliados/central`)

**Evidência (fraca):** "programa de afiliado" teve 1 clique em 1 impressão, na posição 7. A página `/afiliados` tem 490 impressões na posição 3,1, mas isso tem cara de sitelink da busca de marca. Este tema fica por último de propósito: a página `/afiliados` já responde quase tudo, e um post só se justifica se trouxer o ângulo abaixo.

**Fatos travados:**
- Comissão de 30% do pagamento mensal de cada cliente indicado, recorrente, enquanto o cliente continuar ativo, sem teto
- Paga todo mês pela Cakto, com cookie de 60 dias
- Cadastro por formulário (cerca de 2 minutos), aprovação em até 48 horas
- O afiliado recebe link personalizado e um cupom exclusivo de 10% de desconto recorrente pra oferecer ao público
- O kit do afiliado tem logos, regras de uso, prints e textos prontos
- Perfis que a página cita: infoprodutor, consultor de marketing, agência digital, influencer de marketing, gestor de tráfego, líder de comunidade
- A simulação de ganhos da página usa retenção média de 85% ao mês como estimativa, e avisa que o número real varia. Não apresentar valor de ganho como promessa

**Ângulo:** A diferença entre comissão única (afiliado de curso) e comissão recorrente, com uma conta de exemplo usando os 30% e deixando claro que é estimativa. Pra quem já indica ferramenta pra cliente e nunca recebeu por isso.

---
