# Notas por slide: o que dizer e o que mostrar

Base para montar os slides e para o apresentador. Números reais da validação no aparelho (Xiaomi 2412DPC0AG, Android 15, 2026-11-23/24).

## 1. Título e problema (0:30)

- Problema: aceitar cartão por aproximação exige maquininha. Um celular Android com NFC já tem o hardware para conversar com o chip; falta o software que conduz a conversa.
- Proposta: um SDK React Native que transforma o celular em leitor de cartão EMV por aproximação.
- Imagem: `prints/01-cobranca.png`.

## 2. O que o CashTap é e não é (1:00)

- O app integrador faz **uma chamada**: `const result = await capture({ amountCents: 2500 })`.
- O SDK conduz tudo: modal, NFC, diálogo com o chip, timeout, retentativa, cancelamento. Devolve `success | cancelled | timeout | error` com bandeira, número (completo e mascarado), validade e métricas.
- **Inversão de controle:** o integrador não desenha tela nem conhece protocolo de cartão.
- **Não é:** não autoriza pagamento, não usa rede, não é certificado (PCI MPoC / EMV L2-L3). Entrega os dados para outro sistema autorizar.

## 3. Arquitetura (1:00)

| Camada | Linguagem | Papel |
|---|---|---|
| Interface (modal) | TypeScript | Mostra o estado atual |
| Orquestração | TypeScript | Máquina de estados pura: timeout 30 s, até 2 retentativas, cancelamento |
| Ponte | Turbo Module (Nova Arquitetura) | Operações atômicas: ligar leitor, ler, cancelar, eventos |
| Sessão NFC | Kotlin | Reader mode do Android, canal IsoDep com o chip |
| Diálogo EMV | Kotlin puro (sem Android) | Comandos, parser TLV próprio, extração; testado na JVM |

- Frase: "a decisão fica no TypeScript, o trabalho pesado fica no Kotlin, e nenhuma das duas camadas depende de hardware para ser testada."
- Sem bibliotecas de terceiros para EMV/TLV/NFC.

## 4. A conversa com o cartão (1:30)

- 4 etapas = a barra do modal (`prints/03-modal-lendo.png`): **Conexão** (SELECT PPSE: "quais aplicações você tem?"), **Aplicação** (SELECT AID: "quero falar com esta"), **Autorização** (GPO: valor, data, país, número aleatório), **Dados** (READ RECORD: número e validade).
- Visa × Mastercard reais: o Visa entrega tudo no GPO (0 registros, ~194 ms, criptograma "sim"); o Mastercard pede 5 registros (~228 ms, criptograma "não", que só sairia no GENERATE AC).
- Frase: "o cartão é quem conduz: a resposta de cada etapa diz qual é a próxima."
- Slide opcional com diagramas: `prompt-diagramas.md`.

## 5. Robustez (1:00)

- Máquina de estados: Verificando → Aguardando cartão → Lendo → Processando → Sucesso, com desvios para Falha recuperável, Tempo esgotado, Erro e Cancelado.
- Cartão afastado no meio da leitura (o caso mais comum no mundo real) vira **retentativa automática**: "Não foi possível ler · Tentativa 2 de 3", sem o app integrador fazer nada. Se o cartão volta durante a tela de falha, lê na hora.
- Caso real: Mastercard com **3 tentativas** (perdeu o cartão no 7º comando, depois no 1º, leu na 3ª): `prints/extra-diagnostico-mastercard-3-tentativas-transicoes.jpg`.
- Timeout de 30 s medido no aparelho: 30,03 s. Depois dele, o leitor fica desligado de verdade.
- Cancelar durante a leitura espera o comando atual terminar e descarta os dados; o canal com o chip sempre é fechado.

## 6. Segurança do dado (1:00)

- **Mascaramento na origem:** o número sai `123456******7890` já no ponto em que é produzido (`prints/05-resultado.png`, `prints/04-modal-sucesso.png`).
- **Lista de permissões no diagnóstico:** só tags públicas aparecem em claro; todo o resto, inclusive o que é desconhecido, vira `**` (`prints/08-diagnostico-log-mascarado.png`: `5A08****` = número, `5713****` = Track 2).
- Verificado no aparelho: nome do portador, criptograma, Track 2 e IAD mascarados; nenhum número de cartão nos logs do SDK (tag `CashTap`), no export ou no CSV.
- Ressalva honesta: o driver NFC do próprio Xiaomi registra o tráfego bruto, com o número completo, no log do sistema (DT-17). O SDK não controla isso, e é um argumento para a atestação de dispositivo exigida pelo PCI MPoC.
- Sem rede, sem persistência; o número completo aparece uma única vez, no resultado de sucesso.
- Criptograma: o SDK só informa se veio ("sim/não"), nunca o valor.

## 7. Demo ao vivo (2:00)

- Roteiro e plano B em `demo-ao-vivo.md`. Vídeo de reserva: `video/demo-visa-cortado.mp4`.

## 8. Resultados medidos: Sessão 1, preliminar (1:00)

| | Visa | Mastercard | Total |
|---|---|---|---|
| Taxa de sucesso (H1: ≥ 95%) | 10/10 = 100% (IC 95%: 72–100%) | 9/10 = 90% (IC: 60–98%) | 19/20 = 95% (IC: 76–99%) |
| Mediana `t_ciclo` (H2: < 1 s) | 196 ms | 231 ms | 226 ms |
| p90 `t_ciclo` | 249 ms | 284 ms | 266 ms |
| Etapa dominante | GPO, mediana 94 ms | READ, mediana 123 ms (5 registros) | |
| Overhead (ponte + JS) | ~56 ms | ~60 ms | ~58 ms |

- H2 confirmada com folga (~5× abaixo do limite). H1 no limite, com IC largo (n = 10): **preliminar**; as Sessões 2 e 3, em outros dias, completam 60 leituras.
- A única falha teve o cartão entrando e saindo do campo 3 vezes em 2,7 s, sinal de posicionamento (sessão feita sem marca na antena).
- Fonte: `resultados-sessao-1.md`.

## 9. O que o hardware real ensinou (0:45)

Achados que nenhum teste unitário mostraria:
- **Aviso do Android após a leitura** (`prints/10-aviso-android-nfc.png`): o SDK libera o leitor com o cartão ainda encostado e o sistema detecta o cartão de novo, cerca de 300 ms depois (13 de 42 vezes). Solução mapeada (DT-14).
- **Cartão múltiplo:** o Visa tem 3 aplicações (Benefícios, Débito, Crédito) e o SDK escolheu **Benefícios** pela prioridade do cartão; o Mastercard leu o **Maestro (débito)**. Maquininhas perguntam "crédito ou débito?" (DT-12).
- **Mesma tela para casos diferentes:** Elo, corretamente recusado (`prints/09-erro-bandeira-elo.png`), e um Mastercard brasileiro que recusou a aplicação aparecem com a mesma mensagem "Tente Visa ou Mastercard" (DT-10).
- **Carteira digital:** o Apple Pay devolve um token (DPAN), não o número do cartão físico (DT-07).
- **O próprio celular registra o cartão:** o driver NFC do Xiaomi escreve no log do sistema o tráfego bruto, com o número completo. O SDK não vaza, mas a plataforma sim (DT-17).

## 10. Limitações e próximos passos (0:45)

- Hoje o JSON para o backend tem bandeira, número mascarado, validade e tempos, mas **não tem criptograma nem dados EMV** (`prints/06-json-backend.png`).
- Para autorizar de verdade: pacote completo para o emissor (criptograma + dados que entraram no cálculo, campo DE 55), GENERATE AC no Mastercard, dados de terminal configuráveis, PIN/CVM acima do limite, cifrar na origem (P2PE/DUKPT), certificação EMV L2/L3 e PCI MPoC.
- Enquanto não houver backend real, simular o autorizador (mock).
- Lista completa: `docs/debitos-tecnicos.md` (DT-01 a DT-17).
