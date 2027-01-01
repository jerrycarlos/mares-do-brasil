# Marés do Brasil

Portal de marés do litoral brasileiro, com mapa interativo. Mostra o nível previsto agora, a curva do dia, a tábua por data e o mês inteiro, em 55 estações.

> **O nível mostrado é previsão astronômica, não leitura de sensor.** Vento, pressão e ressaca não entram na conta. Não use para navegação.

## O que faz

- Escolha por região, estado, praia, cidade, porto, coordenada ou toque no mapa.
- Modo ao vivo: nível calculado entre a última e a próxima maré da tábua.
- Localização do aparelho, se a pessoa permitir:
  - até 5 km do mar, fixa o ponto do litoral mais próximo;
  - além disso, abre no porto mais próximo.
- Consulta à API em tempo real. Se ela não responder, usa a tábua gravada aqui.

A localização é usada só no navegador e não é enviada a ninguém.

## Como rodar

É um site estático, sem build e sem dependências para instalar.

```bash
python -m http.server 8000
```

Abra `http://localhost:8000`. Fora do `localhost`, a localização só funciona em `https`.

## Arquivos

| Arquivo | Conteúdo |
| :--- | :--- |
| `index.html` | Página, estilos e código |
| `estacoes.json` | 55 estações: nome, coordenada, fuso e nível médio |
| `mares-AAAA.json` | Marés do ano por estação, em pares `[minutos desde a maré anterior, altura em cm]` |
| `pontos.json` | Praias e municípios do litoral |
| `municipios.json` | Demais municípios do Brasil, para a busca |
| `mapa.json` | Linha de costa, lagoas e divisas |

No `index.html`, o atributo `data-api="1"` da tag `<html>` liga a consulta à API. Sem ele, o portal usa só os arquivos.

## Cobertura

De 1º de janeiro de 2025 a 31 de dezembro de 2027. A base tem 7 lacunas em viradas de mês ou de ano, que aparecem como "sem dado".

## Licença de uso

Copyright 2027 J.C.B. dos Santos Junior Tecnologia (J.J. Tecnologia).

O código do portal usa a [PolyForm Noncommercial 1.0.0](LICENSE.md). Em resumo:

- **Pode:** usar, copiar, modificar e distribuir para fins não comerciais, como uso pessoal, estudo e pesquisa. Instituições de ensino, órgãos públicos e organizações beneficentes, ambientais, de saúde e de segurança pública também podem.
- **Ao distribuir:** inclua a licença, ou o endereço dela, e a linha `Required Notice` com o nome do titular.
- **Não pode sem autorização:** uso comercial. Para pedir, abra uma [issue](https://github.com/jerrycarlos/mares-do-brasil/issues).

O código é fornecido sem garantia. Este resumo só ajuda na leitura: o que vale é o texto da licença, em inglês.

A licença cobre o código (`index.html`) e esta documentação. Os arquivos de dados (`.json`) seguem as licenças das fontes abaixo.

## Fontes dos dados e licenças de terceiros

- **Marés:** tábuas da Marinha do Brasil (DHN/CHM), extraídas pelo projeto [Tábua de Maré API](https://github.com/Ddiidev/tabua_mare_api), licença MIT.
- **Linha de costa:** [GSHHG](https://www.soest.hawaii.edu/pwessel/gshhg), licença LGPL, simplificada para este mapa.
- **Divisas estaduais:** IBGE, via [geodata-br](https://github.com/tbrugz/geodata-br), CC0. Fronteiras: [Natural Earth](https://www.naturalearthdata.com/), domínio público.
- **Municípios:** [municipios-brasileiros](https://github.com/kelvins/municipios-brasileiros), licença MIT.
- **Mapa:** [Leaflet](https://leafletjs.com/), licença BSD-2-Clause.

Os avisos de direitos autorais estão em [LICENCAS-DE-TERCEIROS.txt](LICENCAS-DE-TERCEIROS.txt).
