# Prompt: slide com os diagramas do diálogo EMV

Cole o texto abaixo para outro Claude montar o slide. É um slide opcional (de apoio ou apêndice), com três diagramas.

---

Crie **um slide 16:9** com três diagramas que explicam, de forma didática, como um celular Android conversa com um cartão de pagamento por aproximação (NFC/EMV) no projeto CashTap. O público é uma banca e colegas de TI que não conhecem EMV. Tudo em português do Brasil.

**Layout:** o diagrama genérico ocupa a faixa de cima, na largura inteira. Embaixo, lado a lado, o diagrama do Visa (esquerda) e o do Mastercard (direita), com a **mesma escala vertical**, para que a diferença de tamanho entre os dois fique visível. Título do slide: **"O que acontece em 0,2 segundo"**.

**Estilo:** fundo escuro `#0D0A1F`; cor principal roxa `#7C4DFF` (destaques `#B79CFF`); texto `#F5F2FF`, secundário `#B9B0DA`; verde `#3DDC97` para "dado obtido"; âmbar `#FFC46B` para "não feito / fora do escopo". Fonte sans-serif; comandos e códigos (`9000`, AIDs) em monoespaçada. Sem logotipos de bandeira: usar só o nome em texto. Nenhum número de cartão, nem mascarado.

### Diagrama 1: visão geral (genérico)

Fluxo horizontal com 4 etapas, cada uma com um ícone simples, o nome técnico pequeno embaixo e uma analogia em linguagem comum:

1. **Conexão**: `SELECT PPSE`. "Quais aplicações de pagamento você tem?" → o cartão devolve a lista (ex.: crédito, débito).
2. **Aplicação**: `SELECT AID`. "Quero falar com esta aplicação." → o cartão diz do que precisa para continuar.
3. **Autorização**: `GET PROCESSING OPTIONS (GPO)`. O celular manda os dados do "terminal" (valor, data, país, número aleatório) → o cartão responde e diz onde estão os dados.
4. **Dados**: `READ RECORD`. "Me passe os registros." → número do cartão e validade.

Atores nas pontas: à esquerda, **"Celular (SDK CashTap)"**; à direita, **"Chip do cartão"**. As setas vão e voltam entre eles (pergunta e resposta). Abaixo do fluxo, uma faixa com: **"Todas as respostas terminam com o código 9000 = OK. O próprio cartão indica qual é o próximo passo."** No fim, uma seta para fora: **"Resultado para o app: bandeira, número mascarado, validade, tempos"**, e ao lado, em âmbar: **"Autorização no banco: fora do escopo"**.

### Diagrama 2: Visa (leitura real, Visa físico)

Diagrama de sequência vertical com duas raias, **Celular** e **Cartão Visa**, e cada mensagem com o tempo medido:

1. `SELECT PPSE` → resposta com 3 aplicações: "VISA BENEFICIOS", "VISA ELECTRON" (débito) e "VISA CREDITO" · **27 ms**
2. `SELECT AID` (VISA BENEFICIOS, a de maior prioridade) → o cartão pede 9 dados do terminal (PDOL) · **23 ms**
3. `GPO` com valor, moeda (BRL), país (Brasil), data e número aleatório → o cartão devolve **tudo de uma vez**: número, validade e **criptograma (ARQC)** · **75 ms** (a etapa mais lenta, porque o chip faz a criptografia aqui)
4. `READ RECORD`: **não precisa** (riscado ou cinza), **0 ms**

Rodapé do diagrama: **"Total da leitura: ~194 ms · 3 comandos · criptograma: sim"**. Nota pequena: "Perfil qVSDC: dados e criptograma vêm na resposta do GPO."

### Diagrama 3: Mastercard (leitura real, Mastercard físico)

Mesmo formato, raias **Celular** e **Cartão Mastercard**:

1. `SELECT PPSE` → 2 aplicações: "Maestro" (débito) e "Mastercard" · **27 ms**
2. `SELECT AID` (Maestro, a de maior prioridade) → não pede dados do terminal · **18 ms**
3. `GPO` (vazio) → o cartão responde só **onde estão os registros** (AFL): 5 registros · **25 ms**
4. `READ RECORD` × 5 · **116 ms** no total, listados um embaixo do outro:
   - Registro 1: número e validade (+ a lista de dados que o cartão pediria para o criptograma)
   - Registro 4: regras de verificação do portador (PIN)
   - Registro 5: certificado do cartão
   - Registro 6: Track 2
   - Registro 7: certificado do emissor
5. Caixa tracejada em âmbar: `GENERATE AC`, **"geraria o criptograma: fora do escopo (próximo passo)"**

Rodapé: **"Total da leitura: ~228 ms · 8 comandos · criptograma: não"**. Nota pequena: "Perfil M/Chip: dados espalhados em registros; o criptograma só sai num comando posterior."

### Faixa de conclusão (embaixo dos dois)

Uma linha comparativa: **"Mesmo padrão (EMV), implementações diferentes: o Visa concentra o trabalho no GPO; o Mastercard, na leitura de registros. Por isso o SDK segue o que o cartão indica, em vez de uma ordem fixa."**

Entregue o slide pronto para colar na apresentação. Se não couber legível num slide só, divida em dois: (1) visão geral; (2) Visa × Mastercard.
