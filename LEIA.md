# Catálogo de jogos do Camel

Este repositório guarda o arquivo do catálogo de jogos que o app Camel baixa na primeira vez que abre. Não tem código.

Cada versão é uma release `catalogo-<versao>` com dois arquivos:

- `catalogo.db.zst`: o catálogo (SQLite compactado com zstd), com jogos, plataformas, gêneros, séries, empresas, textos e endereços de imagens;
- `catalogo.json`: a versão, o tamanho e a soma sha256 do arquivo compactado e do descompactado, para o app conferir o que baixou.

Os dados foram juntados de fontes públicas sobre jogos. O Camel baixa daqui sozinho; ninguém precisa baixar à mão.
