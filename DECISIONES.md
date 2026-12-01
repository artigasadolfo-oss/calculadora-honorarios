# Calculadora de honorarios · decisiones de criterio

## 01-12-2026 · Letrados contrarios (costas) y partes contrarias (minuta): dos campos
- DG 2.ª F: el +10 % por cada contrario a partir del segundo, máx. 40 %, se refiere a LETRADOS contrarios condenados en costas. Se mantiene solo en la tasación de costas (campo «Letrados contrarios»).
- Criterio del despacho (Adolfo): para minuta o presupuesto, cada PARTE contraria a partir de la segunda suma +10 %, máx. 40 % (campo «Partes contrarias»). Varias partes pueden compartir letrado, por eso son campos distintos y no se mezclan.
- Es criterio propio, no texto de la DG: conviene recogerlo en la hoja de encargo.
- Orden: el incremento por partes contrarias se aplica a la minuta entera y después se reparte entre clientes (DG 2.ª G).
- Letrados vencedores (+20 % por cada uno y se divide): solo tasación de costas.
- LexArt › Herramientas: «Litigantes favorecidos» = clientes (DG 2.ª G), no letrados vencedores. Campos aparte: Partes contrarias (#hon-pcon), Letrados contrarios (#hon-con), Letrados vencedores (#hon-ven).
- Control: comparar_con_script.py 15.839 casos, 0 divergencias (web = calc_icali.py = fac-motor.js). Script: --contrarios (letrados, costas), --partes-contrarias (minuta).
