# Webmap Taió

**Versão 1.0** · Projeto *Taió Plumbing System* (Mestrado em Geologia, UFSC)

🔗 **Acesso:** <https://tplumbingsystem.github.io/TPS_WEBM/webmap_taio.html>

Mapa web (Leaflet) em tela cheia, de página única e sem servidor, para exploração integrada da geologia, das estruturas e dos dados
de campo do sistema intrusivo (soleiras e diques) de Taió.

## Funcionalidades

**Barra superior**
- **Mapa base:** Rico (CARTO Voyager), Satélite (Esri), Relevo (OpenTopoMap) e Hipsometria (raster gerado a partir do MDE).
- **Camadas:** Campo, Geologia Taió, Sill/Dique, Geologia SC, Lineamentos de satélite, Estruturas CPRM, Diques CPRM, Poços, Geoquímica, Estrutural e OSM (rios, estradas, localidades). O botão fica aceso quando a camada está ativa.
- **Vista:** enquadramento da área de Taió ou do panorama regional.

**Legenda lateral** (único painel lateral)
- Seções por camada, com liga/desliga da camada inteira ou de cada item (unidade, classe, tipo).
- Geologia regional com as 24 maiores unidades e o grupo “Outras unidades”.

**Camadas de dados**
- **Pontos de campo:** catálogo unificado, coloridos pela litologia padronizada, nomeados pelo código ITC; popup com atributos.
- **Geologia Taió:** polígonos das unidades sedimentares (Teresina, Serra Alta, Irati, Palermo, Rio Bonito) e depósito quaternário; **Sill/Dique:** polígonos das soleiras e diques.
- **Geologia SC / Estruturas / Diques (CPRM, 1:500.000):** mapa geológico regional recortado no panorama; falhas (azul), fraturas (rosa) e diques.
- **Lineamentos de satélite** positivos (cristas) e negativos (vales), com azimute, comprimento e formação predominante.
- **Dados estruturais** classificados; **Geoquímica** (Alto/Baixo-Ti); **Poços** ANP e SAG (profundidade total, categoria, situação).

## Dados e métodos

- Camadas vetoriais exportadas em GeoJSON (WGS84) com coordenadas arredondadas e geometrias simplificadas para reduzir o tamanho.
- O raster hipsométrico é gerado a partir do MDE de drone e embutido como imagem georreferenciada.
- A página é autocontida; apenas os mapas base dependem de acesso à internet.

## Idioma e navegação

- **Idioma:** o botão **EN / PT**, ao lado do logotipo, alterna a interface entre português e inglês em tempo real (menus, legendas, dicas, popups, rótulos e textos 3D). O padrão é **sempre o português**; o inglês vale na página aberta com `?lang=en`, parâmetro que o botão e os links entre as páginas repassam.
- **Hub:** o botão **← Hub** volta à página inicial do projeto, mantendo o idioma.
- **Tradução:** feita no navegador por dicionário (`tps_i18n_dict.py`, embutido na página por `tps_i18n.py` ao gerar o HTML). Dados de origem em português (por exemplo, descrições de campo e nomes próprios de unidades) permanecem no idioma original.

## Uso

Abra `webmap_taio.html` no navegador (conexão necessária para os mapas base) ou acesse a versão publicada. Clique em feições para ver os popups; use a legenda para filtrar.

## Regenerar os produtos

O repositório contém o HTML publicado e o script gerador. Para regenerar é necessário o conjunto de dados do projeto
(modelo digital de elevação, litologia, pontos de campo, lineamentos, poços), que **não é distribuído** neste repositório.

```bash
python gerar_webmap_taio.py
```

Dependências Python: `geopandas`, `numpy`, `pandas`, `pillow`, `pyproj`, `scipy`, `shapely`.

## Estrutura

```
webmap_taio.html         produto gerado
gerar_webmap_taio.py     gerador
assets/                  logotipo e ícones
```

## Referências

1. Müller, C. (2018). *Caracterização petrográfica e geoquímica de rochas intrusivas do Grupo Serra Geral no município de Taió, Santa Catarina, Brasil*. Trabalho de Conclusão de Curso (Geologia), Universidade Federal de Santa Catarina, Florianópolis. Orientador: B. L. Waichel; coorientador: L. Del Mouro.
2. Milani, E. J.; Melo, J. H. G.; Souza, P. A.; Fernandes, L. A.; França, A. B. (2007). Bacia do Paraná. *Boletim de Geociências da Petrobras*, 15(2), 265–287.
3. Schneider, R. L.; Mühlmann, H.; Tommasi, E.; Medeiros, R. A.; Daemon, R. F.; Nogueira, A. A. (1974). Revisão estratigráfica da Bacia do Paraná. In: *Anais do 28º Congresso Brasileiro de Geologia*, Porto Alegre, SBG, 1, 41–65.
4. Frank, H. T.; Gomes, M. E. B.; Formoso, M. L. L. (2009). Review of the areal extent and the volume of the Serra Geral Formation, Paraná Basin, South America. *Pesquisas em Geociências*, 36(1), 49–57.
5. Peate, D. W. (1997). The Paraná–Etendeka Province. In: Mahoney, J. J.; Coffin, M. F. (eds.), *Large Igneous Provinces*. AGU Geophysical Monograph 100, 217–245.
6. Agafonkin, V. **Leaflet** — an open-source JavaScript library for interactive maps. <https://leafletjs.com>
7. OpenStreetMap contributors. **OpenStreetMap**. <https://www.openstreetmap.org/copyright>
8. CPRM/SGB — Serviço Geológico do Brasil. **Geologia e Recursos Minerais do Estado de Santa Catarina — Mapa Geológico 1:500.000 (SIG SC)**. <https://geosgb.sgb.gov.br>
9. ANP — Agência Nacional do Petróleo, Gás Natural e Biocombustíveis. **Dados abertos — poços**. <https://www.gov.br/anp>
10. Harris, C. R. et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.
11. Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272.
12. Jordahl, K. et al. **GeoPandas**. Zenodo. <https://geopandas.org>; Gillies, S. et al. **Shapely** e **Rasterio**. <https://github.com/shapely/shapely>, <https://github.com/rasterio/rasterio>.

## Licença e uso

- **Código** (scripts de geração e JavaScript das páginas): licença **MIT** — ver [`LICENSE`](LICENSE).
- **Produtos gerados** (HTML, figuras, tabelas derivadas): **CC BY 4.0** — uso, adaptação e redistribuição permitidos com atribuição ao autor.
- **Dados de terceiros** incorporados mantêm as licenças e os termos das fontes originais (tabela em *Créditos e fontes de dados*).
- Os modelos são **interpretativos** e dependem da qualidade e da densidade dos dados de entrada; **não substituem** estudo geológico, hidrogeológico ou geotécnico de detalhe, nem devem ser usados como base única para decisões de engenharia, perfuração ou licenciamento.
- Fornecido “como está”, sem garantias de qualquer tipo.

Bibliotecas e ferramentas de terceiros, com suas licenças: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Créditos e fontes de dados

| Fonte | Uso | Termos |
|---|---|---|
| Levantamento de campo do autor | Pontos, estruturas, lineamentos e MDE de drone | CC BY 4.0 (autor) |
| Geoquímica de rocha total — LABLAM/UFSC, com participação do autor e de Caroline Müller | Amostras e classificação Alto/Baixo-Ti; 17 amostras publicadas em Müller (2018), analisadas no Acme Analytical Laboratories (Vancouver) | Citar Müller (2018) junto com este projeto |
| CPRM/SGB — Mapa Geológico de Santa Catarina 1:500.000 (SIG SC) | Geologia, falhas, fraturas e diques | Dados abertos CPRM/SGB — citar a fonte |
| ANP — tabela de poços (dados abertos) | Posição e profundidade total dos poços | Dados abertos ANP — citar a fonte |
| CPRM (2013) — Mapa Hidrogeológico de Santa Catarina | Poços do Sistema Aquífero Guarani | Citar a fonte |
| OpenStreetMap | Rios, estradas e localidades | ODbL 1.0 — © OpenStreetMap contributors |
| Esri World Imagery | Imagem de satélite | Termos da Esri. Tiles © Esri — Source: Esri, i-cubed, USDA, USGS, AEX, GeoEye, Getmapping, Aerogrid, IGN, IGP, UPR-EGP, and the GIS User Community |
| CARTO | Mapas base | © OpenStreetMap contributors © CARTO |
| OpenTopoMap | Mapa base de relevo | © OpenStreetMap contributors, SRTM; estilo © OpenTopoMap (CC-BY-SA) |

## Agradecimentos

A **Caroline Müller**, pelos dados de laboratório do LABLAM/UFSC, produzidos com a participação dela e do autor. Segundo Müller (2018), as saídas de campo, as análises químicas e as lâminas daquele trabalho tiveram apoio financeiro da Repsol.

## Como citar

> JESUS, A. H. de. **Webmap Taió**, versão 1.0. 2026. Projeto *Taió Plumbing System* — Mestrado em Geologia, UFSC. Disponível em: <https://tplumbingsystem.github.io/TPS_WEBM/webmap_taio.html>.

## Autoria

**Afonso Henrique de Jesus** — Mestrado em Geologia, Universidade Federal de Santa Catarina (UFSC).
Projeto: *Architecture and Geochemical Evolution of the Taió Intrusive Plumbing System* (Taió, SC — Bacia do Paraná).

## Barra e legenda (reorganizadas)

Barra com Mapa base, Vista (com ligar/desligar da legenda e "Limpar" camadas) e as camadas separadas em **Taió** e **Regional**. A legenda tem fundo na cor da identidade (azul-marinho), cabeçalho que recolhe e expande, e amostras de área, linha e ponto.

### Leaflet local

O Leaflet 1.9.4 (licença BSD-2) fica em `vendor/leaflet/` e é embutido no HTML ao gerar a página; ela não carrega mais nada do `unpkg.com`. Só o mapa-base (satélite, relevo) usa rede e continua opcional.
