# FlinterOS · Roadmap

> Atualizado em 12/12/2026
> Legenda: ✅ concluída · 🟡 em andamento · ⚪ não iniciada

## Sobre o projeto

O FlinterOS nasce de um benchmark com 20 apps de rotina, de faculdade e de IA. Nenhum deles junta, num mesmo lugar, a rotina, as aulas, as tarefas da faculdade e as provas que estão chegando. Quero construir esse lugar, pensando não só no meu uso, mas no que outras pessoas também precisam.

O FlinterOS é voltado principalmente para universitários, mas também para quem quer organizar a rotina. A faculdade é um módulo, não uma obrigação. E ele precisa ser leve de verdade: não basta não travar, ele tem que rodar leve no celular.

## Fases

| Fase | Nome | Status | Entregável |
|---|---|---|---|
| 0 | Descoberta ampliada | 🟡 | `docs/01-requisitos.md` |
| 1 | Arquitetura | ⚪ | `docs/02-arquitetura.md` + fluxogramas |
| 2 | Fundação técnica | ⚪ | Stack leve, PWA instalável, deploy no Cloudflare |
| 3 | MVP | ⚪ | Módulos essenciais funcionando, um por vez |
| 4 | Beta | ⚪ | Colegas da faculdade usando e dando retorno |
| 5 | Expansão | ⚪ | IA de captura e o que o beta pedir |

## Onde estou agora

**Fase 0 · Descoberta ampliada**
- [x] Benchmark de 20 apps
- [x] Público definido: universitários, e também quem quer organizar a rotina
- [x] Nome definido: FlinterOS
- [x] Conclusões do benchmark
- [x] Princípios do app, com metas de leveza medidas
- [x] Lista do que é essencial e do que fica de fora
- [ ] `01-requisitos.md` aprovado

**Próximo passo:** escrever o `01-requisitos.md` com o escopo aprovado.

## Decisões registradas

| Data | Decisão |
|---|---|
| 10/12 | Público: universitários, e também quem quer organizar a rotina |
| 10/12 | Nome: FlinterOS |
| 10/12 | Leveza no celular é requisito, não detalhe |
| 12/12 | MVP: Home única com rotina, aulas, tarefas da faculdade e provas próximas |
| 12/12 | MVP: Rotina em seções do tipo área ou projeto |
| 12/12 | MVP: Captura rápida com só o título obrigatório; sem data vai para "A planejar" |
| 12/12 | MVP: subtarefas com um nível e 3 prioridades |
| 12/12 | MVP: "Passar para hoje?" nas tarefas de ontem, sem reagendar sozinho |
| 12/12 | Faculdade (opcional): aulas fixas na Home com presença, faltas restantes com alertas em 70/80/90% e notas pela fórmula de cada professor com o quanto falta para passar |
| 12/12 | Pós-MVP: data em linguagem natural, IA de captura com prévia e no máximo 2 perguntas, captura pelo WhatsApp |
| 12/12 | Princípios: abrir em menos de 1 s num Android médio; igual no Android, no iPhone e na web; núcleo grátis sem limite de matérias; teste sem cartão |
