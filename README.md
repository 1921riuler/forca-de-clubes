# Força de clubes e ligas

Uma nota única para os times de 27 ligas, de 2024 a 2026, ligadas pelos jogos de copas internacionais. A página mostra o ranking de ligas e de clubes, a validação das previsões e a comparação com os fatores de nota de jogadores.

Página: https://1921riuler.github.io/forca-de-clubes/

- **Dados:** API-Football (jogos e placares). A página publica só métricas derivadas.
- **Código e método:** [base-futebol-br/analises/forca](https://github.com/1921riuler/base-futebol-br/tree/main/analises/forca).

Para atualizar, rode `python coleta/coletar_jogos_ligas.py` no fut_data e depois `python analises/forca/analise.py ../forca-de-clubes/dados.json` na base, e faça o commit do `dados.json`.
