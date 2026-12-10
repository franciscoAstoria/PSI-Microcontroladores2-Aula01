# Validação por Pares – Atividade Threads

> **Contexto:** fiquei sem dupla nesta atividade e, com autorização do professor, a validação
> foi feita com assistentes de IA no lugar do par. A revisão do código (seções 1 a 3) foi feita
> pelo **Claude (Anthropic)** a partir do repositório; a seção 4 compara com a revisão feita pelo
> **ChatGPT**. A execução dos testes na placa (seção 5) foi feita por mim, Francisco, seguindo o `TESTES.md`.

## 1. Escopo da revisão
- Branch: `threads`
- Fases revisadas: fase 1 (exemplo com 1 LED), fase 2 (dois LEDs, 1000/500 ms) e fase 3 (desafio, 1000/350 ms), cada uma registrada em um commit
- Arquivos: `src/main.c`, `platformio.ini`, `zephyr/prj.conf`, `zephyr/CMakeLists.txt`
- Método: leitura do código e comparação com os requisitos do README.
  O revisor **não tinha a placa nem o toolchain**, então a compilação e o comportamento real foram
  conferidos na execução dos testes (seção 5).

## 2. Requisitos x implementação

| Requisito do README | Situação |
|---|---|
| Branch `threads` | ✅ |
| Exemplo de piscar LED com threads | ✅ fase 1 |
| Dois LEDs: 1 s e 0,5 s | ✅ fase 2 |
| Desafio: 1 s e 350 ms | ✅ fase 3 |
| Planejamento de testes com resultados esperados | ✅ `TESTES.md` |
| Pull Request + validação | ✅ esta PR |

## 3. Problemas encontrados

| # | Fase | Problema | Gravidade | Recomendação |
|---|---|---|---|---|
| 1 | 2 e 3 | `main()` é `int`, mas usa `return;` sem valor e não tem `return` no final. O compilador avisa (*return with no value*) e o valor de retorno fica indefinido. | Média | Usar `return -1` / `return ret` nos erros e `return 0` no final |
| 2 | 3 | `printk` imprime "LED1: 500 ms" e o comentário da `led1_thread` diz "(500 ms)", mas o código usa 350 ms. A mensagem do serial engana quem está testando. | Média | Montar a mensagem a partir das próprias constantes, para não ficar desatualizada |
| 3 | 1, 2 e 3 | As threads são criadas com `delay = 0`, ou seja, podem rodar antes de o `main()` configurar os GPIOs. Só funciona porque a thread `main` (prioridade 0) tem prioridade maior que as threads (7). Na fase 1 o comentário diz "início adiado" e o `k_thread_start()` não tem efeito. | Média | Definir as threads com `SYS_FOREVER_MS` e liberá-las com `k_thread_start()` só depois da configuração |
| 4 | 2 e 3 | Os GPIOs são configurados como `GPIO_OUTPUT_ACTIVE` (LED aceso) e depois apagados pela thread; a lógica de `toggle` depende do estado inicial. | Baixa | Usar `GPIO_OUTPUT_INACTIVE` + `gpio_pin_set_dt(led, 1/0)`, sem depender do estado anterior |
| 5 | 1, 2 e 3 | As funções das threads têm assinatura `void f(void)`, e não a do tipo `k_thread_entry_t` (`void f(void*, void*, void*)`). | Baixa | Usar a assinatura `k_thread_entry_t` + `ARG_UNUSED` |
| 6 | 2 e 3 | Código duplicado nas duas threads. | Baixa | Extrair uma função comum, ex.: `blink_loop(led, periodo)` |
| 7 | 1 | `K_THREAD_DEFINE` usa os números `512` e `7` em vez das macros `STACK_SIZE` e `THREAD_PRIORITY`. | Baixa | Já resolvido nas fases 2 e 3 |
| 8 | 1, 2 e 3 | Nenhuma forma objetiva de medir o período pelo próprio firmware. | Baixa | Imprimir `k_uptime_get_32()` a cada piscada; nesta entrega a medição foi feita pelo vídeo (T5) |

### Pontos de atenção que permanecem (não são erros)
- **Atraso acumulado:** `k_msleep()` conta a partir do momento em que é chamado, então o tempo gasto
  com o GPIO se soma ao período (bem menos de 1 ms por ciclo). Para os requisitos da atividade é
  desprezível. Uma versão com precisão maior usaria *timeouts* absolutos (`K_TIMEOUT_ABS_MS`) ou `k_timer`.
- **LED RGB compartilhado:** verde e azul são o mesmo LED físico. Quando as piscadas coincidem aparece
  ciano, o que é o esperado.
- **`.vscode/`** versionado com caminhos absolutos do Windows (`C:/PlatformIO/...`). Não afeta o
  firmware, mas pode atrapalhar quem clonar em outra máquina.

## 4. Comparação com a revisão do ChatGPT
_(preencher com os pontos levantados pelo ChatGPT)_

| Ponto levantado | Também encontrado acima? | Observação |
|---|---|---|
| | | |

## 5. Execução dos testes (`TESTES.md`)

| Teste | Resultado | Evidência |
|---|---|---|
| T1 Compilação | ✅ OK (nas fases 2 e 3, apenas o warning do item 1) | — |
| T2 Gravação | ✅ OK | Vídeos das fases |
| T3 LED0 | ✅ OK | Vídeos das fases |
| T4 LED1 | ✅ OK | Vídeos das fases 2 e 3 |
| T5 Vídeo | ✅ OK | Vídeos das fases 2 e 3 |
| T6 Independência | ✅ OK | Vídeos das fases 2 e 3 |
| T7 Estabilidade | ✅ OK | — |
| T8 Reset | ✅ OK | — |

## 6. Parecer
**Aprovado.** Os requisitos funcionais das três fases estão atendidos e todos os testes do `TESTES.md`
passaram na placa. Nenhum dos problemas da seção 3 impede o funcionamento: são questões de robustez e de
qualidade do código. Por isso optei por manter a implementação original (feita em outubro) e deixar esses
itens registrados como recomendações para trabalhos futuros. A PR pode ser aceita.
