# CAPA PIEZO — Placa principal Rev. A · Detalhamento técnico completo

**Autor:** Julio Cesar Campos Machado · Like Look Solutions
**Data do desenho:** 19/12/2026 · **Revisão:** A
**Finalidade deste documento:** registro técnico detalhado da placa para fins de prova de autoria e anterioridade (INPI — modelo de utilidade, prazo de graça até 18/12/2027) e para caracterização de cópia: qualquer placa que reproduza este arranjo — mesmas posições, mesmas trilhas, mesma serigrafia — deriva deste desenho.

> **Nota de honestidade técnica:** as imagens `placa-anotada.jpg` são uma visualização fotorrealista do protótipo montado conforme este desenho (render de bancada), e `placa-layout.png`/`placa-esquematico.png` são os desenhos técnicos vetoriais. Os arquivos de fabricação (Gerber) **não são publicados** — ficam sob guarda do autor, como medida anticópia: o desenho prova a autoria sem entregar a matriz de produção.

---

## 1. Especificações da placa

| Item | Especificação |
|---|---|
| Dimensões | 60 × 40 mm |
| Material | FR4, 1,0 mm de espessura |
| Camadas | 2 (superior: componentes e trilhas de sinal; inferior: plano de terra + barramento) |
| Acabamento | HASL sem chumbo; máscara verde; serigrafia branca |
| Trilhas de sinal | 0,25 mm |
| Barramento DC | 1,5 mm (trilha larga vermelha no desenho) |
| Vias | Ø 0,3 mm furo / 0,6 mm ilha |
| Furos de fixação | 4 × Ø 3,2 mm nos cantos (M3) |
| Componentes | SMD (0805/1206 e QFN), montagem por pasta de solda e forno de refusão ou ferro de ponta fina |
| Pontos de teste | TP1 (barramento DC), TP2 (saída 3,3 V), TP3 (saída 5 V) |

## 2. Componentes explicados um a um (marcadores da imagem anotada)

**① Pads de entrada P1–P7 (ilhas douradas, borda esquerda)**
Sete pares de ilhas onde soldam os terminais das sete fatias de filme piezoelétrico PVDF (28 µm, eletrodos de prata). Cada fatia entrega uma tensão alternada minúscula quando o celular vibra ou o som pressiona a capa. As ilhas são douradas (ENIG) para não oxidar e manter contato estável por anos dentro da capa.

**② Pontes retificadoras D1–D7 (diodos Schottky 1N5819)**
Cada fatia tem **sua própria ponte** de quatro diodos Schottky — este é o coração do desenho e o diferencial do projeto: como cada fatia vibra fora de fase com as outras, retificar separadamente evita que uma fatia "roube" a energia da outra. O Schottky foi escolhido pela queda de tensão baixa (~0,3 V), essencial quando a tensão gerada é de poucos volts. Saídas das sete pontes somam no barramento DC.

**③ U1 — LTC3588-1 (o chip grande, centro)**
Gerenciador de energia de colheita (energy harvesting) da Analog Devices: faz o rastreamento do ponto de máxima potência (MPPT) das fatias, acumula a energia no supercapacitor e regula a saída. É o cérebro da placa: sem ele, a energia colhida se perderia em descasamento de impedância. Ao redor dele ficam os capacitores cerâmicos C2/C4/C5 (desacoplamento) e o resistor R1 (ajuste do MPPT).

**④ C1 — Supercapacitor 1 F / 3,3 V (o cilindro verde)**
O "tanque" da placa: guarda a energia colhida gota a gota até haver o suficiente para entregar carga útil ao celular. Sem ele, a energia viria em pulsos fracos demais para o celular aceitar. 1 farad a 3,3 V armazena ~5,4 joules — o suficiente para pulsos de carga de segundos.

**⑤ U2 — Conversor boost MT3608 (módulo superior direito)**
Eleva a tensão do supercapacitor (2,5–3,3 V) para os **5 V** que a entrada USB-C do celular exige, com o indutor L2 e o divisor R1/R2 ajustando a saída. Só liga quando o supercapacitor atinge o limiar — o LTC3588-1 comanda esse liga/desliga para nunca entregar tensão fora da faixa.

**⑥ J1 — Conector USB-C macho (borda direita)**
A saída da placa: pluga direto na porta USB-C do celular (Redmi Note 14 e qualquer Android USB-C). Entrega 5 V regulados. Na capa final, este conector fica embutido na base da capa, alinhado à porta do aparelho.

**⑦ Barramento DC (trilha larga vermelha) + serigrafia de registro**
A trilha larga que contorna a placa soma a saída das sete pontes e alimenta o U1. A serigrafia branca traz "ENERGY HARVESTER PROTO · REV A · 60×40mm" e os designadores de cada componente — a **impressão digital visual** da placa: cópias tendem a reproduzir até a serigrafia, o que facilita provar a origem.

**⑧ Plano de terra e furos de fixação (cantos)**
A camada inferior é um plano de terra contínuo que blinda a placa contra o ruído do próprio celular (o campo de RF do aparelho poderia induzir tensão falsa nas trilhas sensíveis). Os quatro furos M3 prendem a placa ao chassi interno da capa.

## 3. Lista completa de componentes (BOM)

| Ref. | Componente | Valor/modelo | Função |
|---|---|---|---|
| P1–P7 | Fatias piezoelétricas | PVDF 28 µm, 11 mm de largura | Geram tensão com som/vibração |
| D1–D7 | Pontes retificadoras | 4× 1N5819 por ponte (28 diodos) | Convertem AC de cada fatia em DC |
| U1 | Gerenciador de colheita | LTC3588-1 | MPPT + regulação + comando do boost |
| C1 | Supercapacitor | 1 F / 3,3 V | Acumula a energia colhida |
| U2 | Conversor boost | MT3608 | Eleva para 5 V USB |
| L1/L2 | Indutores | 4,7 µH / 22 µH | Filtragem do U1 e do boost |
| C2/C4/C5 | Capacitores cerâmicos | 10 µF / 1 µF / 100 nF | Desacoplamento e filtragem |
| R1/R2 | Resistores | divisor de ajuste | Define os 5 V de saída |
| J1 | Conector | USB-C macho SMD | Saída para o celular |
| TP1–TP3 | Pontos de teste | ilhas | Medição em bancada |

## 4. Montagem (ordem de soldagem)

1. Pasta de solda nos pads SMD; posicionar D1–D7, U1, U2, L1/L2, C2/C4/C5, R1/R2.
2. Refusão (forno 245 °C pico) ou ferro de ponta fina a 320 °C, do menor para o maior componente.
3. Soldar o supercapacitor C1 (componente alto — por último entre os SMD) e o conector J1.
4. Soldar os terminais das 7 fatias PVDF nas ilhas P1–P7 (fio fino esmaltado, solda rápida para não derreter o filme).
5. Inspeção visual: pontes de solda, polaridade dos diodos (faixa = cátodo) e do supercapacitor.
6. Teste em bancada: vibrar uma fatia e medir TP1 (barramento subindo), TP2 (3,3 V regulados) e TP3 (5 V na saída USB-C).

## 5. Versão Capa 2 (híbrida) — o que muda na placa

A Capa 2 acrescenta, na mesma placa: entrada solar (4 tiras ETFE), um segundo MPPT (BQ25570 ou CN3791) e uma bateria LiPo fina de ~1.000 mAh ao lado do supercapacitor. A placa cresce para 70 × 40 mm mantendo o mesmo arranjo de entrada — o desenho da Capa 2 deriva desta Rev. A.

## 6. Proteção anticópia e registro

1. **Publicação datada:** este documento e os desenhos foram publicados em 19/12/2026 neste repositório público — prova de anterioridade com data e hora de cada commit.
2. **Hashes SHA-256 dos desenhos** (qualquer alteração muda o hash):
   - `placa-anotada.jpg`: `fc0c7c5b499fc7648dde55d4e65ba9828c3929e146c432d38fc562bb82aec961`
   - `placa-layout.png`: `a97cc2cb349dbb85c13c6f656d73921c3c950ed380d0d007adb3b6ada2064d73`
   - `placa-esquematico.png`: `923ee8721201f38e6bebf8ab7ea3a7d80603ba8035aeb648c77b2f640a34af1e`
3. **Serigrafia-assinatura:** nome, revisão e dimensões impressos na placa — cópias que os reproduzam se denunciam; cópias que os removam ainda carregam o arranjo idêntico de componentes e trilhas.
4. **Matriz guardada:** os arquivos Gerber de fabricação não são publicados. Sem eles, copiar exige redesenhar — e o redesenho esbarra neste registro datado.
5. **INPI:** modelo de utilidade em prazo de graça até 18/12/2027; estes desenhos serão os anexos do depósito.
6. **Divulgação registrada:** página do projeto, vídeo, e-mails a fabricantes e publicações datadas compõem o dossiê (ver seção "Registro público de autoria" na página).

## Rev. B — supercapacitor achatado (19/12/2026)
A pedido do autor ("não tem capacitor achatado? esse capacitor enorme no meio da placa"), o C1 cilíndrico da Rev. A (1 F/3,3 V, ~12 mm de altura) foi substituído por um **supercapacitor prismático achatado de 1,5 F / 2,7 V, 21 × 14 × 2,2 mm** (formato CAP-XX DMV750 e equivalentes; amostras US$ 4,95–15). Energia armazenada ≈ 5,5 J — equivalente ao tanque original. Resultado: o componente mais alto da placa passa a ter 2,2 mm e a capa final cai de ≈ 9,7 mm para **≈ 8,3 mm** de espessura. Foto da placa Rev. B: `imagens/placa-revb.jpg` (SHA-256 `0d442a0a8369b078a09edfbdbe82b4c7c6d68aca248fed8f078336661e291311`). A Rev. A permanece documentada acima como registro; a Rev. B é a versão de produção.
