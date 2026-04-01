# Simulador de Fragmentação IPv4 / IPv6 & PMTUD

**Versão 1.1** — remontagem exclusiva no host destino (RFC 791 / RFC 8200)

Simulador interativo em HTML puro (sem dependências) para estudo dos mecanismos de fragmentação de pacotes IPv4, Path MTU Discovery (PMTUD) em IPv4 e IPv6, e o problema de Black Hole PMTUD.

---

## Fundamentos Teóricos

### 1. Fragmentação IPv4 (RFC 791)

O protocolo IPv4 foi projetado com fragmentação como mecanismo nativo. Quando um pacote precisa atravessar um enlace cujo MTU (Maximum Transmission Unit) é menor que o tamanho do pacote, o roteador naquele ponto divide o datagrama em fragmentos menores.

**Estrutura do cabeçalho IPv4 relevante para fragmentação:**

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  IHL  |      |   Flags   |      Fragment Offset (13 bits)     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               +
```

- **Identification (16 bits):** valor único por datagrama original; copiado em todos os fragmentos.
- **Flags (3 bits):** bit DF (Don't Fragment) e bit MF (More Fragments).
- **Fragment Offset (13 bits):** posição dos dados deste fragmento em relação ao início do payload original, em unidades de **8 bytes**. Isso implica que cada fragmento (exceto o último) deve ter tamanho de dados múltiplo de 8 bytes.

**Algoritmo de fragmentação:**

```
maxData = floor((MTU_enlace - tamanho_cabeçalho_IP) / 8) * 8
```

Para cada fragmento exceto o último: `MF = 1`  
Para o último fragmento: `MF = 0`

**Regra fundamental (RFC 791 §3.2):**

> Qualquer roteador no caminho pode fragmentar um datagrama. Entretanto, a **remontagem ocorre exclusivamente no host destino final**. Roteadores intermediários encaminham os fragmentos individualmente sem remontar, mesmo que o MTU do enlace seguinte seja suficiente para acomodar o datagrama original.

Isso significa que após a fragmentação num roteador, os fragmentos individuais percorrem todos os enlaces subsequentes de forma independente e chegam ao destino como fragmentos separados, onde o host remonta o datagrama original.

**Overhead gerado pela fragmentação:**

Cada fragmento adicional introduz um cabeçalho IP de 20 bytes. Para `N` fragmentos:

```
overhead = (N - 1) × 20 bytes
```

---

### 2. IPv6 e Fragmentação (RFC 8200)

O IPv6 adotou uma abordagem radicalmente diferente. A fragmentação é responsabilidade **exclusiva da fonte**, nunca dos roteadores intermediários.

**Quando um roteador IPv6 encontra um pacote maior que o MTU do enlace:**

1. **Descarta** o pacote.
2. Envia um **ICMPv6 Tipo 2 "Packet Too Big"** de volta à fonte, informando o MTU do enlace congestionante.
3. A fonte, ao receber o ICMPv6 PTB, **fragmenta o pacote** adicionando um **Fragment Extension Header** de 8 bytes antes de reenviar.

**Estrutura do Fragment Extension Header (RFC 8200 §4.5):**

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |   Reserved    |      Fragment Offset    |Res|M|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Identification                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Tamanho máximo de payload por fragmento IPv6:**

```
maxPayload = PMTU - 40 (cabeçalho IPv6 base) - 8 (Fragment Extension Header)
```

**Regra fundamental (RFC 8200 §4.5):**

> Roteadores IPv6 **nunca** fragmentam. A remontagem ocorre **exclusivamente no host destino final**.

---

### 3. Path MTU Discovery — IPv4 (RFC 1191)

PMTUD é um mecanismo para descobrir o menor MTU ao longo do caminho (Path MTU) sem precisar fragmentar na rede. O host envia pacotes com **DF=1 (Don't Fragment)**. Se um roteador receber um pacote com DF=1 maior que o MTU do enlace, ele deve:

1. **Descartar** o pacote (não pode fragmentar).
2. Enviar **ICMP Tipo 3 Código 4 "Fragmentation Needed, DF bit set"** à fonte, contendo o MTU do enlace congestionante.

A fonte atualiza sua cache PMTU e reenvia o pacote com o tamanho ajustado.

**Cache PMTU** é mantida por host de destino, com timeout tipicamente de 10 minutos (RFC 1191 §6.3).

---

### 4. PMTUD Black Hole (RFC 2923 / RFC 4821)

Um **PMTUD Black Hole** ocorre quando firewalls ou roteadores filtram mensagens ICMP do tipo 3/4. A fonte envia pacotes com DF=1, o roteador descarta sem retornar ICMP, e a fonte nunca descobre o problema. O TCP entra em loop de retransmissões sem conseguir reduzir o MSS.

**Sintoma:** conexões TCP estabelecem normalmente (pacotes pequenos do handshake passam), mas travam ao tentar transferir dados.

**Soluções:**

- `iptables --TCPMSS --clamp-mss-to-pmtu` (MSS clamping na borda da rede)
- DPLPMTUD — Datagram Packetization Layer PMTU Discovery (RFC 8899): sondagem ativa sem depender de ICMP
- RFC 4821 (Packetization Layer PMTU Discovery): aumenta MSS gradualmente e detecta perdas

---

## Operação do Simulador

### Interface

O simulador possui três modos selecionáveis por abas:

**IPv4 — Fragmentação:** simula o comportamento padrão do IPv4 onde roteadores fragmentam pacotes. Mostra quais enlaces causam fragmentação, quantos fragmentos são gerados, o overhead de cabeçalhos, e demonstra que a remontagem ocorre exclusivamente no Host B (destino final).

**IPv6 — PMTUD:** simula o mecanismo de descoberta de Path MTU do IPv6. Primeiro o pacote original é enviado; roteadores com MTU insuficiente descartam e retornam ICMPv6 PTB. A fonte então fragmenta com Fragment Extension Header e os fragmentos percorrem todo o caminho até o destino para remontagem.

**IPv4 — PMTUD (DF=1):** simula a descoberta de Path MTU via ICMP no IPv4, incluindo o cenário de Black Hole onde ICMP é filtrado.

### Controles

**Slider de tamanho do pacote:** ajusta o tamanho do datagrama de 100B a 4000B. O valor inclui o cabeçalho IP. Valores acima do MTU de algum enlace do cenário ativarão fragmentação ou ICMPs.

**Seletor de cenário:**

| Cenário | Descrição | MTUs ao longo do caminho |
|---------|-----------|--------------------------|
| Básico | Ethernet → ADSL → Fibra | 1500 → 1492 → 576 → 9000 |
| Túnel GRE | Overhead de 24B por enlace de túnel | 1500 → 1476 → 1476 → 1500 |
| Misto | Ethernet + PPPoE + ATM AAL5 | 1500 → 1492 → 1400 → 1500 |
| DF Black Hole | ICMP filtrado, simula firewall | 1500 → 576 → 1500 → 1500 |

**Botões:**

- `▶ Enviar pacote` — inicia a simulação automática passo-a-passo.
- `→ Próximo passo` — avança manualmente um passo por vez.
- `↺ Resetar` — limpa o estado e reinicia.

### Painel visual

**Canvas de topologia:** exibe os cinco nós (Host A, três roteadores, Host B) e os enlaces com seus MTUs. Cores dos enlaces indicam a relação com o pacote atual: verde (pacote cabe), amarelo (próximo ao limite), vermelho (fragmentação necessária). Partículas azuis representam pacotes sem fragmentação; partículas laranjas representam fragmentos; partículas vermelhas representam mensagens ICMP retornando à fonte. O Host B (destino) é destacado em verde para enfatizar que é o único ponto de remontagem.

**Painel de fragmentos:** exibe a estrutura dos fragmentos em trânsito, com blocos coloridos representando cabeçalho IP (laranja), payload (azul) e flag MF (roxo). No step de remontagem, exibe explicitamente que o Host B é o único ponto de remontagem.

**Log:** registro textual de cada evento com referências às RFCs relevantes.

**Estatísticas:** contador de fragmentos, overhead total de cabeçalhos, Path MTU descoberto, e número de drops/ICMPs.

---

## Experiências Propostas

### Experiência 1 — Impacto do MTU mínimo no número de fragmentos

**Objetivo:** observar como o MTU do enlace mais restritivo determina o número de fragmentos e o overhead gerado.

**Configuração:** Modo IPv4, cenário Básico (MTU mínimo = 576B no enlace ADSL).

**Procedimento:**

1. Ajuste o pacote para 576B e execute. Observe: 0 fragmentações (pacote cabe).
2. Ajuste para 600B e execute. Observe: fragmentação no enlace ADSL (MTU 576B). Quantos fragmentos? Qual o overhead?
3. Ajuste para 1500B e execute. Observe o número de fragmentos gerados no enlace de 576B.
4. Ajuste para 4000B e execute. Compare o número de fragmentos com o caso de 1500B.

**Cálculo esperado para 1500B no enlace de 576B:**

```
maxData = floor((576 - 20) / 8) * 8 = floor(556 / 8) * 8 = 69 * 8 = 552B
payload_original = 1500 - 20 = 1480B
número_de_fragmentos = ceil(1480 / 552) = ceil(2.68) = 3
overhead = (3 - 1) * 20 = 40B
```

**Pergunta:** por que o MTU 9000B do enlace final não reduz o número de fragmentos? Os fragmentos chegam ao Host B como fragmentos separados — e é o Host B quem remonta, não o Router 3.

---

### Experiência 2 — Overhead de cabeçalho em túnel GRE

**Objetivo:** compreender como encapsulamento GRE reduz o MTU efetivo e causa fragmentação em pacotes que "caberiam" em Ethernet padrão.

**Configuração:** Modo IPv4, cenário Túnel GRE (MTU nos enlaces de túnel = 1476B).

**Procedimento:**

1. Ajuste o pacote para 1476B e execute. O pacote passa sem fragmentar.
2. Ajuste para 1500B e execute. Observe fragmentação nos enlaces GRE.
3. Explique por que o MTU é 1476B: cabeçalho GRE (4B) + cabeçalho IP externo (20B) = 24B de overhead. MTU do enlace físico (1500B) − 24B = 1476B disponível para o pacote interno.
4. Compare o número de fragmentos com o cenário Básico para o mesmo tamanho de pacote.

**Pergunta:** no modo IPv6, com pacote de 1500B no cenário Túnel GRE, qual seria o tamanho máximo do payload por fragmento? Dica: `PMTU - 40 (IPv6 base) - 8 (Fragment EH) = 1476 - 48 = 1428B`.

---

### Experiência 3 — PMTUD IPv6 versus fragmentação IPv4 para o mesmo caminho

**Objetivo:** comparar o comportamento dos dois protocolos diante do mesmo gargalo de MTU.

**Configuração:** cenário Básico, pacote de 1500B.

**Procedimento:**

1. Execute no modo **IPv4 — Fragmentação**. Anote: número de fragmentos, overhead, onde ocorre a fragmentação, onde ocorre a remontagem.
2. Clique Resetar. Execute no modo **IPv6 — PMTUD**. Anote: número de ICMPv6 PTB enviados, onde ocorre a fragmentação (fonte), PMTU descoberto, overhead por fragmento (Fragment EH).
3. Compare:

| Aspecto | IPv4 | IPv6 |
|---------|------|------|
| Quem fragmenta | Roteadores | Apenas a fonte |
| Quando fragmenta | Imediatamente no gargalo | Após receber ICMPv6 PTB |
| Overhead por fragmento extra | 20B (IP header) | 8B (Fragment EH) |
| Roteadores processam fragmentos | Encaminham (podem refragmentar) | Encaminham sem processar |
| Remontagem | Host destino | Host destino |

**Pergunta:** qual abordagem é mais eficiente em termos de processamento nos roteadores? Por quê o IPv6 introduz o Fragment Extension Header de 8B em vez de reaproveitar campos do cabeçalho base?

---

### Experiência 4 — Black Hole PMTUD e diagnóstico

**Objetivo:** observar o comportamento de uma conexão TCP diante de um firewall que filtra ICMP, entender por que isso é um problema grave e conhecer as soluções.

**Configuração:** Modo IPv4 — PMTUD (DF=1), cenário DF Black Hole.

**Procedimento:**

1. Ajuste o pacote para 576B e execute. O pacote passa (menor que o MTU mínimo do caminho). Observe que não há ICMP.
2. Ajuste para 577B e execute. Observe: o roteador descarta silenciosamente (sem retornar ICMP). O simulador exibe "BLACK HOLE".
3. Ajuste para 1500B e execute. Mesmo resultado — a fonte nunca descobre o problema.

**Por que o TCP trava:** o handshake TCP usa pacotes SYN/SYN-ACK pequenos (< MTU em qualquer enlace), então a conexão é estabelecida. Ao tentar enviar dados com MSS negociado (geralmente 1460B), os pacotes são descartados silenciosamente. O TCP retransmite os mesmos pacotes sem reduzir o MSS, pois nunca recebe ICMP informando o problema.

**Diagnóstico na prática:**

```bash
# Teste de conectividade com diferentes tamanhos (Linux)
ping -M do -s 576 <destino>   # MTU probe, DF=1, 576B payload
ping -M do -s 1472 <destino>  # 1472 + 28 (ICMP+IP headers) = 1500B

# Verificar cache PMTU (Linux)
ip route get <destino>
ip tcp_metrics show

# MSS clamping (solução imediata na borda)
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN \
  -j TCPMSS --clamp-mss-to-pmtu
```

**Pergunta:** explique por que o MSS clamping resolve o problema sem depender de ICMP. Em qual camada OSI ele opera e em qual ponto da rede deve ser aplicado?

---

### Experiência 5 — ATM AAL5 e o problema de alinhamento de 8 bytes

**Objetivo:** compreender por que o Fragment Offset é expresso em unidades de 8 bytes e como isso afeta o cálculo real dos fragmentos no cenário ATM.

**Configuração:** Modo IPv4, cenário Misto (ATM AAL5, MTU = 1400B).

**Procedimento:**

1. Ajuste o pacote para 1401B e execute. Observe a fragmentação no enlace ATM.
2. Calcule manualmente o número esperado de fragmentos:

```
payload_original = 1401 - 20 = 1381B
maxData = floor((1400 - 20) / 8) * 8 = floor(1380 / 8) * 8 = 172 * 8 = 1376B
número_de_fragmentos = ceil(1381 / 1376) = 2
fragmento 1: 20B header + 1376B data, offset=0,  MF=1
fragmento 2: 20B header +    5B data, offset=172, MF=0
```

3. Ajuste para 2801B e recalcule:

```
payload_original = 2801 - 20 = 2781B
número_de_fragmentos = ceil(2781 / 1376) = ceil(2.02) = 3
fragmento 1: 20B header + 1376B data, offset=0,   MF=1
fragmento 2: 20B header + 1376B data, offset=172, MF=1
fragmento 3: 20B header +   29B data, offset=344, MF=0
```

4. Observe que o último fragmento (29B de dados) é ineficiente — mas é inevitável.

**Por que unidade de 8 bytes?** O campo Fragment Offset tem 13 bits, o que permite representar offsets de 0 a 8191. Para maximizar o tamanho máximo do datagrama reassemblado, cada unidade vale 8 bytes: máximo = 8191 × 8 = 65528B de payload, compatível com o campo Total Length de 16 bits (máximo 65535B − 20B de header = 65515B de payload).

**ATM AAL5 e fragmentação:** o MTU de 1400B no enlace ATM é um exemplo real de como tecnologias de enlace distintas têm MTUs diferentes. ATM usa células de 53 bytes; AAL5 agrupa células em frames de até 65535B, mas o MTU IP sobre ATM é limitado pela configuração do PVC e overhead do encapsulamento (LLC/SNAP: 8B, geralmente configurado para 1500B ou 1400B dependendo da operadora).

**Pergunta:** se um pacote de 1500B já fragmentado em dois fragmentos (F1=1400B, F2=120B) encontrar um segundo enlace com MTU de 800B, quais fragmentos serão refragmentados? Calcule os fragmentos resultantes para F1. Lembre-se: roteadores podem refragmentar, mas nunca remontam.

---

## Referências

- RFC 791 — Internet Protocol (IPv4), DARPA, 1981
- RFC 1191 — Path MTU Discovery, Mogul & Deering, 1990
- RFC 2923 — TCP Problems with Path MTU Discovery, Lahey, 2000
- RFC 4821 — Packetization Layer Path MTU Discovery, Mathis & Heffner, 2007
- RFC 8200 — Internet Protocol, Version 6 (IPv6) Specification, Deering & Hinden, 2017
- RFC 8899 — Datagram Packetization Layer PMTUD, Fairhurst et al., 2020
