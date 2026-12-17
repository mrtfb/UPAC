# Versão 2026-12-17 (v48) — diferencial a jusante da saída BACKUP conforme os 30 mA da casa

- Separador 2, nova pergunta (só com backup em série, S5b/S5/S6): «Os circuitos da casa já têm diferenciais de 30 mA próprios?»
- Sim, todos → a jusante da BACKUP fica um 300 mA tipo A **instantâneo** (sem S), selectivo por tempo com o 300 mA S do lado da rede; não se repete o 30 mA. Nunca dois 300 mA S em série.
- Não / só alguns / não sei → 30 mA tipo A (de preferência 2 ou 3, por grupos: iluminação, tomadas, zonas húmidas).
- O IΔn do instantâneo segue o que a terra permite (o mesmo do lado da rede); com Re que só permite 30 mA, aviso.
- S5 (quadro à parte): o antigo opcional 100 mA S foi substituído. Por defeito: ligado (30 mA) se a casa não tem 30 mA; desligado (troço em classe II) se tem — o geral de 30 mA do Q.G.E. também conta.
- Unifilar, aba 2b, lista de material, avisos, cartões e memória descritiva seguem a escolha; nota da alternativa (300 mA S existente a jusante do comutador + 300 mA na linha GRID).
Antes: versoes/v-2026-12-15 (v47).
