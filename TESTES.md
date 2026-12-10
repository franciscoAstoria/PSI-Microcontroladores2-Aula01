# Planejamento de Testes – Atividade Threads

## Objetivo
Verificar se o firmware com **threads do Zephyr** pisca dois LEDs da FRDM-KL25Z de forma
independente e nos períodos pedidos, nas três fases da atividade:

| Fase | LED0 (verde) | LED1 (azul) |
|---|---|---|
| Fase 1 – Exemplo com 1 LED | troca de estado a cada 500 ms (período de 1 s) | — |
| Fase 2 – Dois LEDs | 1 piscada a cada 1000 ms | 1 piscada a cada 500 ms |
| Fase 3 – Desafio | 1 piscada a cada 1000 ms | 1 piscada a cada 350 ms |

> "Piscar a cada X ms" = o LED acende uma vez a cada X ms (período X ms).
> Tempo aceso em cada piscada (`BLINK_DURATION`): 200 ms na fase 2 e 150 ms na fase 3.

## Ambiente
- Placa FRDM-KL25Z conectada pela porta **OpenSDA** (USB)
- VS Code + PlatformIO, framework Zephyr 4.2 (`framework-zephyr@~3.40200.0`)
- Monitor serial do PlatformIO (`pio device monitor`, 115200 baud)
- Celular para filmar os LEDs (de preferência em câmera lenta / 60 fps) e cronômetro

## Observação importante sobre a placa
Na FRDM-KL25Z, `led0` (verde) e `led1` (azul) são **o mesmo LED RGB**. Quando as duas
piscadas coincidem, a cor vista é **ciano** (verde + azul). Isso é o comportamento
esperado, não um defeito, e é justamente o que mostra as duas threads rodando ao mesmo tempo.

---

## T1 – Compilação
**Procedimento:** PlatformIO → *Build*.
**Resultado esperado:** `SUCCESS`, sem erros. Nas fases 2 e 3 é esperado um *warning*
`return with no value` no `main()` (registrado na validação, sem impacto no funcionamento).

## T2 – Gravação e inicialização
**Procedimento:** PlatformIO → *Upload*; abrir o monitor serial; apertar *RESET* na placa.
**Resultado esperado:** firmware gravado sem erros; os LEDs começam a piscar logo após o reset.
Nas fases 2 e 3 o serial mostra `LED0: 1000 ms | LED1: 500 ms` (na fase 3 o texto não foi
atualizado para 350 ms; ver item 2 da validação).

## T3 – Período do LED0 (contagem visual)
**Procedimento:** contar as piscadas **verdes** durante 30 s cronometrados.
**Resultado esperado:** 30 piscadas (tolerância ±1).

## T4 – Período do LED1 (contagem visual)
**Procedimento:** contar as piscadas **azuis** durante 30 s (filmar e contar no vídeo, pois são rápidas).
**Resultado esperado:**
- Fase 2 (500 ms): 60 piscadas (±1)
- Fase 3 (350 ms): 85 ou 86 piscadas (30 000 / 350 ≈ 85,7)

## T5 – Medição do período pelo vídeo (teste objetivo)
**Procedimento:** filmar os LEDs a 30 ou 60 fps; num editor/player que avance quadro a quadro,
anotar o instante em que o LED acende em 10 piscadas seguidas e calcular a média dos intervalos.
**Resultado esperado** (precisão limitada pelo quadro: ±33 ms a 30 fps, ±17 ms a 60 fps):
- LED0: média de **1000 ms**
- LED1: média de **500 ms** (fase 2) ou **350 ms** (fase 3)
- LED aceso por cerca de 200 ms (fase 2) ou 150 ms (fase 3) em cada piscada

## T6 – Independência entre as threads
**Procedimento:** observar os dois LEDs por 60 s e procurar o padrão de coincidência.
**Resultado esperado:**
- Nenhum LED trava, para ou muda de ritmo quando o outro pisca.
- Na fase 3, as piscadas voltam a coincidir (ciano) a cada **7 s** (MMC de 1000 e 350 ms). Na fase 2, coincidem a cada 1 s.
- O período de um LED não muda se o outro tiver o período alterado (comparar T3 entre a fase 2 e a fase 3: o LED0 continua com 30 piscadas em 30 s).

## T7 – Estabilidade
**Procedimento:** deixar rodando por 5 min e conferir no fim.
**Resultado esperado:** os dois LEDs continuam piscando no mesmo ritmo; nenhuma mensagem de erro
ou *fault* no serial.

## T8 – Reset
**Procedimento:** apertar *RESET* três vezes, com a placa rodando.
**Resultado esperado:** em todas as vezes o programa reinicia, imprime a mensagem inicial e volta a piscar normalmente.

---

## Registro dos resultados

| Teste | Fase 1 | Fase 2 | Fase 3 | Evidência |
|---|---|---|---|---|
| T1 Compilação | OK | OK (warning esperado no `return`) | OK (warning esperado no `return`) |
| T2 Gravação | OK | OK | OK |
| T3 LED0 | OK | OK | OK |
| T4 LED1 | n/a | OK | OK |
| T5 Vídeo | n/a | OK | OK |
| T6 Independência | n/a | OK | OK |
| T7 Estabilidade | OK | OK | OK |
| T8 Reset | OK | OK | OK |

Vídeos de Evidência

Video fase 2:
https://github.com/user-attachments/assets/54cd69e2-9cf0-421d-a288-1b9f7ed30097


Video fase 3 (desafio):
https://github.com/user-attachments/assets/1798c7f0-5b8c-4b5c-80e0-ae60d76b2658



Todos os testes foram executados com sucesso. Os vídeos de cada fase estão na pasta do repositório.
