# Fluxos no navegador (TEC e mentoria Tutory)

Notas práticas para quando o agente trabalha no navegador **já logado do próprio usuário**
(Claude in Chrome ou similar). Nada aqui coleta dados de terceiros nem acervo de questões:
são as respostas e os números do próprio usuário. Nunca digite senha; se aparecer login, peça ao usuário.

## TecConcursos (TEC)

Chamadas feitas de uma página logada do TEC, com `Accept: application/json, text/plain, */*`
e, nos POST, o cabeçalho `X-XSRF-TOKEN` (valor do cookie `XSRF-TOKEN`).

| Para quê | Chamada |
|---|---|
| Respostas de um caderno, questão a questão | `GET /api/cadernos/<id>/questoes/<n>?atualizarCronometro=false` → `questao.{alternativaSelecionada, numeroAlternativaCorreta, correcaoQuestao, nomeMateria, nomeAssunto, tipoQuestao, numeroQuestoesResolvidas, alternativas[] (strings HTML)}` |
| Contar questões de um filtro | `POST /api/questoes/contagem/filtros` (form: `universo=&formato=OBJETIVA&gerarEmSerie=false&caderno=&filtros[i].tipo=MATERIA\|ASSUNTO\|CARGO\|FILTRO_QUESTAO&filtros[i].id=…`) → `{"int": n}` |
| **Quantas o usuário já resolveu** num assunto | contagem(`ASSUNTO`) − contagem(`ASSUNTO` + `FILTRO_QUESTAO=REMOVER_AS_QUE_RESOLVI`). Conta cada questão uma vez (repetições não somam). |
| Árvore de assuntos | `GET /api/materias/<id>/assuntos?formato=OBJETIVA&universo=` (com `contagem` geral por nó) |
| Adicionar questão a caderno | `POST /api/cadernos/<id>/questoes/adicionar-questao-a-caderno` (form `idQuestao=`) |
| Criar caderno direto por filtros | `POST /api/cadernos/gerar-caderno` (form: `caderno=&universo=&formato=OBJETIVA&formaEscolherQuestoes=ALEATORIA&nomeCaderno=…&pastaDestino=<id da pasta>&abrirEmModoCurso=false&gerarEmSerie=false&totalQuestoes=N` + `filtros[i].tipo/id` como na contagem) → `{id, mensagem}` |
| IDs das questões de um filtro | `POST /api/questoes/filtros` (form `formato=OBJETIVA&universo=&pagina=` + `filtros[i]…`) → `{questoes:[ids]}` |
| Árvore de cargos | `GET /api/cargos?formato=OBJETIVA&hierarquico=true&nome=<trecho>` |

Cuidados aprendidos:
- **Limite de taxa**: ~100 chamadas rápidas → HTTP 429 por mais de 5 min. Espere ≥2,5 s entre chamadas
  e trate 429 com pausa de 30 s. Laços longos: rode em segundo plano na página e consulte o progresso.
- **Ler uma questão move a posição atual do caderno no servidor.** Só leia com o usuário em pausa e, ao
  final, leia de novo a questão onde ele parou (a primeira em branco) para devolver a posição.
- Passar do fim do caderno volta para a questão 1: pare pelo total conhecido, não por erro.
- O campo de cronômetro da API costuma vir 0; o tempo real está no cronômetro da página (e ele pode ficar
  pausado). Sem cronômetro confiável, estime pelo ritmo (~2,3–2,5 min/questão) e **diga que é estimativa**.
- Nunca digite na página de questões sem confirmar o foco: teclas soltas são atalhos (marcam alternativa).
- Não reproduza enunciados/alternativas para o usuário além do necessário para explicar o próprio erro.

## Mentoria Tutory

Chamadas pelo objeto da própria página (`XHRreq.request('POST', url, obj, …)`, com `jsAluno.id`):

| Para quê | `POST` | Corpo |
|---|---|---|
| Lançar questões (por assunto e data) | `/intent/cadastrar-lancamentos-questoes-manual` | `assunto_id, data (DD/MM/AAAA), questoes, acertos` |
| Lançar tempo numa meta | `/intent/cadastrar-tempo-pomodoro` | `pomodoros = JSON {assunto_id: {modalidade_id: segundos}}` |
| Concluir meta | `/intent/cadastrar-cumprimento-meta` | `meta_id` (= `value` do checkbox da meta), `realizado=1` |
| Sinalizar assuntos já estudados | `/intent/cadastrar-assuntos-estudados` | `ids[]` (ids da página Marcar Assuntos) → devolve a nova data final |

- Na página de metas, cada meta tem `input[type=checkbox]` com `data-assun-id`, `data-modal-id`
  (17 caderno de exercícios, 34 estudo, 36 revisão, 37 exercício) e `value` = id da meta.
- A lista de lançamentos (`/painel/questoes/lancamento`) tem a data em `a.btn-remove[data-data]`;
  use para conferir o total do dia depois de lançar. A lixeira apaga todas as linhas idênticas.
- **"Progresso do Plano" (`/painel/desempenho`) não conta questões nem tempo**: mostra a % de metas
  concluídas por assunto, por modalidade, no plano atual. Replanejar zera essa contagem. Para que assuntos
  estudados antes (ou fora das metas) apareçam, use "Sinalizar Assuntos já Estudados" — com a lista
  confirmada pelo usuário, de preferência embasada no "já resolvidas" do TEC (critério usado: ≥ 6 questões).
- O número "horas de estudo" no topo das metas não é o tempo de um bloco; some os lançamentos.
- Acertos e evolução por assunto ficam em Análise de Questões (`/painel/dashboards/?id=4`).

## Avaliar uma sessão (ciclo que funcionou)

1. Na pausa: ler o caderno no TEC (só as questões novas desde a última leitura), agrupar por assunto.
2. Ler os enunciados **só das erradas** para achar o padrão (artigo de lei, conceito) e anotar na nota do dia.
3. Lançar no Tutory por assunto da meta + tempo; conferir o total do dia na lista de lançamentos.
4. Separar "refazer erros" de "questões novas" ao dar a taxa do dia (a primeira puxa a média para baixo).
5. Se o mesmo erro volta em blocos seguidos, recomendar leitura da lei seca em vez de mais questões.
6. No fim: concluir as metas trabalhadas, gerar flashcards dos erros e um relatório HTML do dia.

## Montar o caderno do dia
1. Ler as metas do dia no Tutory e mapear cada assunto para o id do TEC (`/api/materias/<id>/assuntos`).
2. Criar o caderno com o primeiro bloco via `gerar-caderno` (cargos + assunto + `REMOVER_AS_QUE_RESOLVI`, `REMOVER_ANULADAS`, `REMOVER_DESATUALIZADAS`).
3. Para os outros blocos: pegar os ids com `/api/questoes/filtros`, sortear a quantidade e adicionar uma a uma (≥2,5 s entre chamadas). As questões entram na ordem em que foram adicionadas.
4. Muitos filtros de cargo numa só chamada (≈60+) fazem a API responder vazio: dividir em lotes de 20.
5. Se o assunto não tem questões não resolvidas nos cargos-alvo, completar com cargos de nível parecido (sem os que o aluno excluiu) e descontar as que já vieram do pool principal.
6. **Filtrar por ano**: `filtros[i].tipo=ANO&filtros[i].id=<ano>` (vários ANO = OU). Use 2015+ por padrão: nos cargos de perito ~metade do acervo é ≤2014 (lei antiga, p.ex. Prova antes do Pacote Anticrime). Se o pool 2015+ ficar vazio, amplie para cargos de nível parecido (Escrivão/Investigador/Agente de PC), não para anos antigos.
7. Dimensione pelo tempo que o aluno tem: ~20 questões por hora (≈3 min cada).
8. `gerar-caderno` não aceita filtro `QUESTAO`; crie com um filtro de assunto e `totalQuestoes=1` e adicione o resto. O `/api/enums/filtros-questao` não existe (devolve HTML).
9. Conferir o total na página do caderno (`/questoes/cadernos/<id>`): ids repetidos não entram duas vezes.

## Caderno de erros (recurso nativo do TEC)

Na página do caderno, aba **Estatísticas**: cada linha (Resolvidas, Acertos, Erros, Em branco, Favoritas, Anotadas) tem um ícone "Criar um novo caderno apenas com as questões que errou/…". Ele abre "Gerar Caderno" com o nome padrão "Erradas: <caderno>" e a pasta do original; Salvar cria o caderno já com as questões exatas. Prefira isso a montar por ids com `adicionar-questao-a-caderno`.
