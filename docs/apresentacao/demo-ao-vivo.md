# Demo ao vivo: cobrança com Visa na câmera

Slide 7 · cerca de 2 min · a câmera mostra o celular e o cartão (a tela não é espelhada).

## Checklist (30 min antes)

- [ ] Celular carregado (> 50%) e fora da tomada, se o cabo atrapalhar o enquadramento.
- [ ] **NFC ligado.** Abrir o app e conferir o chip **"NFC pronto"**.
- [ ] **Não perturbe** ligado: nenhuma notificação aparece na câmera.
- [ ] **Economia de bateria desligada** para o app (o HyperOS pode matar o processo).
- [ ] Tempo de tela desligar: 10 min ou mais.
- [ ] Na mesa, **só o Visa bom** (o que tem 3 aplicações). Elo, voucher e o Visa `6A81` guardados longe.
- [ ] Ensaiar 3 cobranças seguidas no ponto da antena: as 3 precisam ler de primeira.
- [ ] Deixar o app na tela de cobrança com o valor **R$ 25,00** digitado, sem tocar em Cobrar.
- [ ] **Plano B aberto no notebook:** `docs/apresentacao/video/demo-visa-cortado.mp4` (26 s, Visa, R$ 25,00; reserva extra: `demo-mastercard-128.mp4`).
- [ ] Câmera enquadrando o celular apoiado na mesa e a mão com o cartão.

## Roteiro (falas e ações)

| Tempo | Ação | Fala sugerida |
|---|---|---|
| 0:00 | Mostrar o celular na câmera, na tela de cobrança | "Este é o app de exemplo. Ele faz o papel de um app de loja qualquer que integrou o CashTap." |
| 0:10 | Mostrar o valor | "O app só sabe o valor: vinte e cinco reais. Ao tocar em Cobrar, ele faz uma única chamada ao SDK, e daqui para a frente quem conduz é o SDK." |
| 0:20 | Tocar **Cobrar R$ 25,00** | "Abriu o modal do SDK, o leitor NFC está ligado e o timeout de 30 segundos começou." |
| 0:30 | Mostrar o cartão na mão, ainda longe | "Este é um Visa por aproximação comum." |
| 0:35 | **Encostar o cartão** no ponto da antena e deixar parado | "Agora acontecem as quatro etapas que vimos no slide anterior: pergunta pelas aplicações, escolhe a Visa, manda os dados do terminal e recebe os dados do cartão…" |
| 0:36 | (vibração dupla e check verde) | "…e pronto. Duzentos milissegundos." |
| 0:40 | Afastar o cartão | "Se aparecer um aviso do Android aqui, é o próprio sistema detectando o cartão depois que o SDK libera o leitor. Já está mapeado como melhoria." *(só se o aviso aparecer)* |
| 0:45 | Mostrar a tela de resultado na câmera | "O app recebeu bandeira, número mascarado, validade e o tempo de leitura. O número completo nunca aparece na tela nem em log." |
| 1:00 | Voltar aos slides (prints 07 e 08) | "O que a câmera não mostra está no diagnóstico: o tempo de cada etapa e as respostas do cartão já mascaradas. São estes prints, da mesma leitura." |

Pontos para não esquecer:
- Encostar e **deixar parado** até a vibração dupla. Não fazer o movimento rápido de maquininha.
- Se a primeira aproximação falhar ("Não foi possível ler · Tentativa 2 de 3"), **aproveitar**: "isso é a retentativa automática; o SDK pede para aproximar de novo, sem o app fazer nada". Encostar de novo.

## Plano B

| Situação | O que fazer |
|---|---|
| Falhou uma vez | Encostar de novo: a retentativa é automática e serve de demonstração. |
| Falhou nas 3 tentativas | Tocar **Tentar novamente** (cobra o mesmo valor) e encostar com calma no ponto da antena. |
| "NFC desligado" | Painel rápido, ligar o NFC: o modal volta sozinho para "Aproxime o cartão". |
| App travou ou nada responde | "Para não depender do ao vivo, gravei esta mesma cobrança": tocar o vídeo de reserva. |
