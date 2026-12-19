# Capa 3 — a geração que conversa com a casa (19/12/2026)

A terceira geração da Capa Piezo fecha o ecossistema: além de colher som/movimento (piezo) e luz (solar), ela **recebe energia do transmissor de cômodo do projeto Bocal Sem Fio** — a mesma ressonância magnética de 6,78 MHz que alimenta as lâmpadas. Em casa, o celular carrega **sem fio, sem base e sem encostar em nada**: basta estar no cômodo.

## Como funciona
- **Bobina receptora** na traseira da capa: Ø 60 mm, 12 espiras de fio Litz 0,1 mm × 60, indutância ≈ 9 µH, fator Q ≈ 110 em 6,78 MHz.
- **Capacitor de ressonância** em série: C = 1/(ω²L) ≈ 61 pF (NP0, 100 V) — sintoniza a bobina exatamente na frequência do transmissor.
- **Retificação síncrona** (MOSFETs de baixo Rds(on) + controlador) — eficiência ≈ 92% na conversão CA→CC.
- **Gerenciador de carga** entrega 5 V/9 V ao conector USB-C da capa; o celular carrega como se estivesse no cabo.
- **Prioridade inteligente de fontes:** campo do cômodo (forte) > solar (médio) > piezo (sempre presente). O barramento de CC soma as três fontes; nenhuma briga com a outra.

## Potência honesta (calculada a partir do campo do transmissor do Bocal Sem Fio)
- A 1 m do transmissor: **≈ 8–12 W** (carga rápida de verdade)
- A 2 m: **≈ 3–5 W** (carga normal)
- A 3 m / borda do cômodo: **≈ 0,5–1,5 W** (mantém e sobe devagar)
- Fora de casa: solar + piezo continuam (Capa 2) — a Capa 3 nunca fica "morta".

A bobina do celular é menor que a do bocal da lâmpada (60 mm contra 44 mm de diâmetro útil maior e posição fixa), por isso a potência cai com a distância mais rápido — física, não defeito. O uso ideal: celular na mesa, no sofá ou na cabeceira, dentro do cone útil do transmissor (≈ 2 m de raio).

## Placa da Capa 3 (evolução da Rev. A)
- Mesma base 60 × 40 mm; acrescenta: bobina receptora (trilha impressa em espiral na face externa ou fio Litz colado), capacitor de sintonia 61 pF, ponte síncrona e controlador de carga 9 V.
- Espessura total da capa: ≈ 11 mm (bobina + ferrite fino de blindagem de 0,2 mm atrás da bobina, para não aquecer o aparelho).

## Preço
- **US$ 69 / R$ 349** (pré-lançamento) · **US$ 89 / R$ 449** (lançamento)
- Custo industrial estimado: ≈ US$ 23 (bobina + eletrônica de recepção sobre a base da Capa 2).
- Margem do fabricante: atacado ≈ US$ 46 → ≈ US$ 23 brutos por unidade; kit casa (transmissor do Bocal + Capa 3) pode ser vendido junto — sinergia dos dois projetos.

## Registro
Capa 3 concebida e publicada em 19/12/2026 como parte do mesmo registro de autoria; entra no mesmo prazo de graça do INPI (até 18/12/2027) como evolução do modelo de utilidade.
