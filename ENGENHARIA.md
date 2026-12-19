# Capa Piezo Geradora — Redmi Note 14 (Julio)

Projeto: Julio Cesar Campos Machado + Muse · 2026-12-18

## Aparelho-base (o Xiaomi do Julio)
- Redmi Note 14 4G (24117RN76L): 163,25 × 76,55 × 8,16 mm · 196,5 g · traseira plástica
- Bateria 5.500 mAh (21,3 Wh) · carga turbo 33 W · USB-C
- Módulo de câmera ≈ 40 × 40 mm no canto superior esquerdo

## Desenho da capa
- **7 fatias PVDF** de 11 mm de largura cobrindo a traseira: 6 tiras longas abaixo do módulo de câmera + 1 tira ao lado dele
- Área ativa ≈ **85 cm²** (de ≈ 95 cm² úteis; recorte só da câmera)
- Camadas: traseira do celular → adesivo acústico 0,2 mm → PVDF 28 µm com eletrodos de prata → blindagem EMI (malha de cobre) → FPC flexível (1 par de trilhas por fatia) → TPU 1,0 mm
- Espessura final ≈ 9,7 mm (8,16 + ~1,5) · peso extra ≈ 18 g

## Circuito (na base da capa)
1. Cada fatia gera AC própria
2. **Ponte retificadora por fatia** — evita cancelamento de fase entre fatias (o segredo do arranjo em fatias)
3. Barramento DC comum
4. **LTC3588-1** (colheita com MPPT + buck, feito para piezo)
5. Supercapacitor 1 F / 3,3 V (buffer)
6. Boost 5 V → injeta no **USB-C do próprio Redmi** (sem abrir o celular, sem perder garantia)

## Potência real esperada (estimativas de literatura PVDF)
| Situação | Potência | Efeito |
|---|---|---|
| Música/voz no ambiente (70 dB) | ≈ 4 µW | LED/sensor |
| Bolso, caminhando | ≈ 0,25 mW | ~1% do standby |
| Vibração forte (carro/moto) | ≈ 8 mW | ~25% do standby |
| Carga completa só com piezo | — | não é o uso; é complemento |

Uso certo: standby mais longo, sensores, LED de emergência, prova de conceito mensurável.
Custo estimado do protótipo: R$ 180–350 em peças (filme PVDF, LTC3588-1 ou módulo equivalente, supercap, FPC/placa, capa TPU).

## Próximos passos possíveis
1. Lista de peças com links/preços reais para montar o protótipo
2. Medir a geração real com o painel Medidor ao Vivo + multímetro (comparar com a estimativa)
3. Versão 2: somar microfone piezo acústico (a ideia original do experimento da Lâmpada Virtual)
