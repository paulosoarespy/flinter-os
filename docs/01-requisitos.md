# FlinterOS · 01 · Requisitos

> **Fase:** 0 · Descoberta ampliada
> **Status:** 🟡 Em revisão
> **Data:** 12/12/2026
> **Autor:** Paulo Henrique Soares

## Objetivo

Quero construir um único lugar que, ao ser aberto, responda de imediato à pergunta "o que eu faço agora?". Esse lugar precisa entender que a vida de um universitário não se divide em caixas separadas: a rotina, as aulas, os trabalhos e as provas acontecem no mesmo dia e disputam a mesma energia.

O FlinterOS também é um case do meu portfólio, construído do zero e documentado em cada etapa. Por isso, mais do que o app pronto, o processo importa: as fases, as decisões e os checkpoints ficam registrados para mostrar como eu penso e trabalho.

## Problema

O problema não é a falta de tempo, e sim a falta de um lugar de controle. Tarefas, prazos da faculdade e ideias ficam espalhados entre aplicativos, anotações e memória. Nos poucos momentos livres, gasto energia tentando lembrar e decidir o que fazer, em vez de simplesmente fazer.

Quando fui olhar o mercado, analisei 20 apps de rotina, de faculdade e de IA, e nenhum deles junta numa mesma tela a rotina, as aulas do dia, as tarefas da faculdade e as provas que estão chegando. Os apps de rotina não sabem o que é uma disciplina, e os apps de faculdade não sabem o que é a vida fora dela. Os brasileiros resolvem uma parte cada, quase sempre só as faltas. E os que usam IA custam caro e não conversam de verdade antes de cadastrar.

## Público

O FlinterOS é voltado principalmente para universitários, mas também para qualquer pessoa que queira organizar a rotina. Por isso, a faculdade é um módulo opcional: quem não estuda usa a Rotina e a Captura rápida, e o app funciona completo do mesmo jeito.

## Princípios

**Leve de verdade.** Não basta não travar: o app precisa rodar leve no celular. A meta é abrir em menos de 1 segundo num Android médio, e essa meta vai ser medida, não estimada.

**Igual em todo lugar.** O app funciona da mesma forma no Android, no iPhone e na web. Num país onde o Android domina, ele não pode ser a versão de segunda classe.

**Justo no preço.** O núcleo é grátis e não limita o número de matérias nem de tarefas, porque é exatamente esse tipo de limite que mais irrita quem usa apps de faculdade. Se um dia houver plano pago, o teste grátis não vai pedir cartão.

**O app sugere, eu decido.** Nada é reagendado ou cadastrado sem que eu veja e confirme.

## Formato

O FlinterOS será um app web progressivo (PWA), instalável na tela inicial do celular e com cara de aplicativo comum. Ele é pensado primeiro para o celular, mas funciona bem no computador. Os dados sincronizam entre os dispositivos, e o acesso é feito com a conta Google.

## Escopo do MVP

**Home.** É a primeira tela e responde ao "o que eu faço agora?". Ela reúne a rotina do dia, as aulas de hoje, as tarefas da faculdade e as provas e trabalhos que estão chegando.

**Rotina.** Organizo a vida fora da faculdade em seções. Cada seção é uma área, algo contínuo como Leitura ou Treino, ou um projeto, algo com começo, meio e fim, que ganha uma visão de progresso. As tarefas podem se repetir e a recorrência pode ser editada a qualquer momento.

**Captura rápida.** Anoto uma tarefa ou ideia no momento em que ela aparece, sem pensar onde ela se encaixa. Só o título é obrigatório. Sem data, a tarefa vai para "A planejar", e o app me lembra de dar uma data depois.

**Regras das tarefas.** As subtarefas têm um nível só, para o app não virar uma lista de micropassos. A prioridade tem três níveis: urgente, importante e normal. Quando uma tarefa de ontem não foi feita, o app pergunta "passar para hoje?", em vez de reagendar sozinho.

## Faculdade

Este módulo é opcional e cobre o que nenhum app que analisei cobre por completo.

**Aulas.** A partir dos horários das matérias, o app gera as aulas. Elas aparecem na Home como itens fixos, que não se arrastam como tarefas, e marco a presença ali mesmo.

**Faltas.** O app calcula quantas faltas ainda posso ter em cada matéria e me avisa quando chego a 70%, 80% e 90% do limite.

**Notas.** Cada professor tem a sua fórmula, então cada avaliação é cadastrada com tipo, data e peso, e as avaliações podem ser agrupadas em médias intermediárias. Ao lançar uma nota, o app recalcula a média e mostra quanto preciso tirar no que falta para passar.

## O que fica para depois

Depois do MVP, a Captura rápida vai entender datas escritas em linguagem natural, como "sexta" ou "toda terça". Em seguida vem a IA de captura por conversa, por texto e por áudio: ela cadastra o que entendeu, mostra uma prévia antes de salvar e faz no máximo duas perguntas, preenchendo o resto com padrões que eu corrijo. Também quero permitir a captura pelo WhatsApp, mandando uma mensagem ou um áudio para o FlinterOS.

Outras funcionalidades ficam para as fases seguintes, depois que o MVP estiver em uso de verdade: a integração com o Google Agenda, as notificações e o funcionamento offline.

## Tecnologias

O back-end e o deploy vão rodar no Cloudflare, porque quero aprender back-end de verdade: construir a API, modelar o banco e implementar a autenticação com as minhas próprias mãos. A stack do front-end será escolhida na Fase 2, com a leveza como critério principal. Todo o código e a documentação ficam no GitHub, e o aprendizado faz parte do processo.

## Critério de sucesso

Vou considerar o MVP um sucesso quando abrir o FlinterOS todos os dias e souber o que fazer sem consultar nenhum outro lugar. Na fase de beta, o sucesso é ver colegas da faculdade usando o app por conta própria depois da primeira semana.

## Checkpoint da Fase 0

- [x] Objetivo e problema definidos
- [x] Benchmark de 20 apps
- [x] Público definido
- [x] Princípios definidos
- [x] Escopo do MVP fechado
- [ ] Requisitos aprovados

**Próxima fase:** 1 · Arquitetura
