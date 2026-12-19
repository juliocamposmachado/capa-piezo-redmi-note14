# Capa 2 — Híbrida Piezo + Solar · Engenharia

Projeto: Julio Cesar Campos Machado + Muse · 18/12/2026

## Conceito
A Capa 2 soma uma segunda fonte à Capa Piezo: **tiras solares flexíveis intercaladas entre as fatias piezoelétricas**. O piezo colhe vibração, movimento e som o tempo todo; o solar carrega de verdade quando há luz. Duas fontes, um barramento — energia em 100% do tempo de uso.

## Layout (Redmi Note 14, traseira 163,25 × 76,55 mm)
- 4 fatias piezo de 9 mm + 4 tiras solares de 14 mm, intercaladas (P-S-P-S-P-S + par ao lado da câmera)
- Área solar ≈ 55 cm² · área piezo ≈ 35 cm² · recorte só do módulo de câmera (40×40 mm)
- Espessura final ≈ 10,2 mm (+2,0 mm sobre o aparelho) · peso extra ≈ 26 g

## Camadas (de dentro para fora)
1. Traseira plástica do Redmi Note 14
2. Adesivo acústico 0,2 mm
3. Fatias PVDF 28 µm + eletrodos de prata (zonas piezo) / células solares flexíveis mono 18% encapsuladas em PET (zonas solares)
4. Blindagem EMI (malha de cobre)
5. FPC flexível — trilhas piezo e trilhas solares separadas
6. Capa TPU transparente 1,0 mm (transparência ≥ 90% para não roubar luz do solar)

## Circuito híbrido
- **Ramo piezo:** retificação por fatia → LTC3588-1 (MPPT piezo)
- **Ramo solar:** MPPT solar dedicado (BQ25570 ou CN3791) — cada fonte com seu MPPT, uma não rouba da outra
- **Barramento DC comum:** supercapacitor 1 F (pulsos) + bateria LiPo fina 3,7 V ≈ 1.000 mAh (reserva)
- **Saída:** boost 5 V → USB-C do próprio celular

## Desempenho (estimativas: célula flexível 18%, área solar 55 cm²)
| Situação | Solar | Piezo | Total |
|---|---|---|---|
| Sol pleno (meio-dia) | ≈ 990 mW | até 8 mW | **≈ 1 W** |
| Sol da manhã/tarde | ≈ 495 mW | até 8 mW | ≈ 0,5 W |
| Dia nublado | ≈ 148 mW | até 8 mW | ≈ 0,15 W |
| Ambiente interno claro | ≈ 4 mW | 0,1–8 mW | ≈ 10 mW |
| Bolso / noite | 0 | 0,1–8 mW | gotejo piezo |

- 1 hora de sol pleno ≈ **4,6% da bateria** (21,3 Wh); carga completa ≈ 21 h de sol pleno acumulado
- O solar entrega ≈ **120× a energia do piezo** em sol pleno — é ele que transforma a capa em carregador de verdade; o piezo garante que nunca zere

## Peças adicionais (sobre a Capa 1)
- Tiras/células solares flexíveis 5 V (corte sob medida ou painéis flexíveis pequenos)
- Módulo MPPT solar BQ25570 ou CN3791
- Bateria LiPo fina 3,7 V 1.000 mAh
- Preços reais em levantamento (ver PECAS.md)

## Preço sugerido
- Pré-lançamento mundial: **US$ 59 · R$ 299**
- Lançamento: **US$ 79 · R$ 399**
- Custo industrial estimado ≈ US$ 17/unidade → lucro bruto ≈ US$ 18/unidade no atacado
- Cenário moderado (2% da base Xiaomi = 3,37 mi un/ano): ≈ **US$ 61 milhões** de lucro bruto/ano para a fabricante
