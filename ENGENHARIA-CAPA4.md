# Capa 4 Hexagonal — engenharia (19/12/2026)

**Inventor:** Julio Cesar Campos Machado · Like Look Solutions
**Base:** teoria do Multiplicador Hexagonal (site irmão:
https://juliocamposmachado.github.io/hexagonal-multiplicador/)

## O que muda em relação às gerações anteriores

| Geração | Fontes de energia | Arranjo |
|---|---|---|
| Capa Piezo (1) | Vibração/som (PVDF) | 7 fatias com retificação própria |
| Capa 2 | Piezo + solar | 4 fatias piezo + 4 tiras solares |
| Capa 3 | Piezo + solar + campo do cômodo (6,78 MHz) | Bobina receptora Ø 60 mm |
| **Capa 4 Hexagonal** | **Piezo em favo + solar + campo do cômodo** | **30 hexágonos piezo combinados por diodos num nó comum (V0), com Dickson de partida** |

## O favo hexagonal

A traseira da capa é coberta por **30 pastilhas hexagonais** de filme
piezoelétrico (PVDF ou PZT fino), cada uma com seu diodo Schottky para o nó
comum V0 — exatamente as entradas V₁ do diagrama hexagonal original do
inventor. Por que favo, e não fatias:

1. **Modos de vibração diferentes por posição:** a traseira do celular vibra
   em modos distintos conforme o ponto (caminhada, bolso, mesa com som).
   Pastilhas pequenas e independentes colhem cada modo sem que uma região em
   contrafase cancele a outra — o mesmo princípio de diversidade espacial do
   anel de bobinas do Bocal Sem Fio v2.
2. **Falha graciosa:** uma pastilha danificada tira 1/30 da área, não 1/7.
3. **Identidade visual:** o favo dourado é reconhecível à distância — a
   assinatura da linha, como o anel hexagonal do bocal.

## Eletrônica

- Cada hexágono → diodo Schottky próprio → nó comum V0 (combinação por
  diodos; nenhuma pastilha descarrega outra).
- **Dickson/Cockcroft–Walton de 2 estágios** entre o nó V0 e o LTC3588-1:
  vibração fraca entrega <1 V por pastilha; o multiplicador levanta a tensão
  até a faixa de partida do LTC3588-1 sem esperar o acúmulo lento. O
  multiplicador para de render no estágio 3 sob carga — por isso 2 estágios.
- Solar (tiras da Capa 2, ≈55 cm²) e bobina de 6,78 MHz (Capa 3) entram no
  mesmo barramento DC por seus conversores próprios (BQ25570/CN3791 e
  retificação síncrona) — **todas as fontes somam num barramento só**.
- Supercapacitor 1 F + bateria fina de reserva + boost USB-C 5 V, como nas
  gerações anteriores.

## Desempenho honesto (estimativas a medir no protótipo)

- **Piezo em favo:** mesma ordem de grandeza das fatias (microwatts a
  miliwatts conforme a vibração). O ganho esperado do favo é de
  **aproveitamento de modos** — estimativa de +20–40% sobre o filme único em
  vibração de caminhada, a confirmar em bancada. O favo não cria energia:
  organiza a colheita.
- **Solar:** ≈1 W em sol pleno (como a Capa 2) — continua sendo a fonte
  dominante fora de casa.
- **Campo do cômodo:** 8–12 W a 1 m (como a Capa 3) — a fonte dominante em
  casa.
- A Capa 4 é a primeira geração em que **nenhuma fonte espera a outra**: sol,
  vibração e campo do cômodo carregam ao mesmo tempo.

## Preço

Pré-lançamento **US$ 79 · R$ 399** · lançamento US$ 99 · R$ 499. Custo
industrial estimado ≈ US$ 26/unidade (30 pastilhas + 30 diodos substituem as
7 pontes da placa atual; o restante da eletrônica é herdado).

## Registro

Concebida e publicada em 19/12/2026, no mesmo registro de autoria e prazo de
graça do INPI (até 18/12/2027). A reivindicação de novidade é o **arranjo**:
favo hexagonal de pastilhas piezoelétricas combinadas por diodos com
multiplicador de partida, integrado a solar e recepção ressonante num único
barramento — a confirmar por busca de anterioridade.
