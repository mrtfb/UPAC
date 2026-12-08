# Versão 2026-12-08 (v44) — inversores Solis S6-EH3P e lista DGEG actualizada

- Lista de inversores certificados do SERUP (DGEG) descarregada de novo a 08-12-2026: 3958 modelos (eram 3906 a 27-10-2026). Entram, entre outros, o S6-EH3P18K02-NV-YD-L e os S6-EH3P30/37.5/40/50/60K-H (21A).
- Os S6-EH3P já constavam da lista DGEG, mas não do catálogo de inversores da app (`inverters.json`), por isso não apareciam nas combinações. Entram 20 modelos trifásicos híbridos, todos com «Ficha conferida» (PDF em `fichas/`):
  - S6-EH3P8/10/12/15/18K02-NV-YD-L (bateria de baixa tensão 48 V), da ficha comercial PT (enviada pelo Fábio; confere com o manual EUR V1.3). 8–12K: MPPT1 20 A (1 entrada) + MPPT2 40 A (2 entradas); 15–18K: 2 × 40/42 A, 2 entradas por MPPT. Corrente de passagem 50 A.
  - S6-EH3P5/6/8/10K-H-EU (alta tensão), ficha DE.
  - S6-EH3P12/15/20K-H (na DGEG como …K-ND-H), ficha PRT V1.4.
  - S6-EH3P30/40/50K-H (1.ª versão, 40 A por MPPT), ficha PRT V1.8.
  - S6-EH3P30/37.5/40/50/60K-H(21A), do manual EUR.
- Dados escritos por `fichas_pdf.py` (bloco «Solis S6-EH3P»).
Antes: versoes/v-2026-12-03 (v43).
