# Capa Piezo Geradora — Redmi Note 14

**Projeto de Julio Cesar Campos Machado** · Rádio Tatuapé FM · Like Look Solutions

Uma capa de celular que colhe energia de vibração e som com **fatias piezoelétricas (PVDF)** cobrindo a traseira inteira do aparelho, retifica cada fatia separadamente e injeta a energia colhida de volta no próprio celular pelo USB-C — sem abrir o aparelho.

![Render da capa piezo](imagens/render-capa-piezo.webp)

## O desenho

![Desenho técnico](imagens/desenho-piezo-redmi-note14.png)

## Como funciona

1. **7 fatias PVDF** de 11 mm cobrem a traseira (recorte só do módulo de câmera 40×40 mm) — ≈ 85 cm² de área geradora
2. Cada fatia gera corrente alternada com vibração, movimento e som
3. **Ponte retificadora por fatia** — o segredo do arranjo: sem isso, fatias em fases diferentes se cancelam
4. Barramento DC comum → **LTC3588-1** (colheita com MPPT) → supercapacitor 1 F (buffer)
5. Boost 5 V injeta no **USB-C do próprio celular**

## Aparelho-base

Redmi Note 14 4G: 163,25 × 76,55 × 8,16 mm · bateria 5.500 mAh (21,3 Wh) · traseira plástica.
Com a capa: ≈ 9,7 mm de espessura, +18 g.

## Potência real esperada (estimativas de literatura PVDF)

| Situação | Potência | Efeito |
|---|---|---|
| Música/voz no ambiente (70 dB) | ≈ 4 µW | LED/sensor |
| Bolso, caminhando | ≈ 0,25 mW | ~1% do standby |
| Vibração forte (carro/moto) | ≈ 8 mW | ~25% do standby |

Honestidade de engenharia: o piezo **não carrega o celular sozinho** — ele estica o standby, alimenta sensores e serve de emergência. O protótipo mede o valor real.

## Lista de peças

Em levantamento com preços reais de mercado brasileiro — ver `PECAS.md` (atualizado em seguida).

## Documentos

- `ENGENHARIA.md` — engenharia completa: camadas, circuito, números
- `imagens/` — desenho técnico (PNG/SVG) e render

## Origem

O projeto nasceu do experimento de captação de energia do som do quarto (a "Lâmpada Virtual" que sobe e desce com o som dos microfones) e da pergunta: *e se a traseira inteira do celular fosse o captador?*

---
© 2026 Julio Cesar Campos Machado — projeto aberto para estudo e reprodução com crédito.
