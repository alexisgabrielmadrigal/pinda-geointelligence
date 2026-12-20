# Pinda GeoIntelligence
Dashboard estático em português, sem backend, com projeção Web Mercator, tiles OpenStreetMap (conexão com provedor necessária), matriz de 42 recortes urbanos e simulação determinística.

## Dados
- IBGE Censo 2022: https://www.ibge.gov.br/cidades-e-estados/sp/pindamonhangaba.html
- Mapa urbano municipal de 17 de fevereiro de 2020: https://www.pindamonhangaba.sp.gov.br/site/wp-content/uploads/2020/02/MAPA-COMPLETO.pdf
- Pontos de referência: OpenStreetMap via Mapcarta; os identificadores dos nós são mantidos no catálogo no app.js. Não há limites oficiais.

## Interface de integração
O adaptador de dados aceita JSON com source (string de identificação da base e período) e records (array de objetos region, age, mode, day, hour, count). Não são aceitos registros duplicados, valores negativos, dimensões desconhecidas ou dados não agregados. Combinações ausentes são marcadas como não informadas. Importação não persistente. Para conectar API futura, adaptar carregamento mantendo o mesmo contrato e validar origem, completude e anonimização. Em produção, usar backend com controle de acesso, agregação e validação, banco PostgreSQL/PostGIS, ETL e treinamento/validação de modelo; essas etapas não estão executadas.

## Street analysis (pilot)
44 names of documented urban streets/corridors. The street simulation is independent of the neighborhood simulation and is not an empirical probability. Daily peak is the contiguous interval containing the highest modeled hourly volume whose adjacent hours retain at least 80% of peak. The age-specific share is profile volume divided by all age groups' volume on the same street, day, mode and time. Street locations link to OpenStreetMap address search; no invented road geometry. Import contract: replace region with street (exact catalogue name), with same age, mode, day, hour, count fields and source. No mixing of missing cells with simulation.

## PGV
62 initial catalogued references from municipal education inventory (2018; historical), municipal news, health information, tourism, Diocese and institutional schedule sources. Scope: regional association or documented street address; no asserted proximity without network geometry. Published schedules are compared with day/hour; unknown schedules stay unknown. Qualitative hypotheses cannot establish demographic predominance or cause and do not change simulated mobility counts. Manual records are session-local and unverified. CSV export preserves source, scope, evidence, schedule and qualitative observations.
