# Site de Camila M. S. Bagli

Site institucional de uma página: Fisioterapeuta e Terapeuta Integrativa, Ribas do Rio Pardo/MS e online.

## Arquivos

- `index.html`: o site pronto, com CSS e JavaScript embutidos.
- `fotos/`: as fotos otimizadas que o `index.html` usa (geradas pelo `build.py`). Ficam fora do HTML para a página carregar rápido e o WhatsApp conseguir montar a prévia do link.
- `og-image.jpg`: imagem que aparece ao compartilhar o link (WhatsApp, Instagram, Facebook).
- `apple-touch-icon.png` e `favicon-32.png`: ícones do site.
- `fonte/`: tudo o que gera o site.
  - `template.html`: estrutura, textos e estilo.
  - `build.py`: dados da profissional (nome, WhatsApp, endereço, CREFITO, domínio) e geração do `index.html`.
  - `gerar_imagens.py`: gera a imagem de compartilhamento e os ícones.
  - `fotos/`: fotos usadas no site.

## Como atualizar

1. Dados (CREFITO, WhatsApp, endereço, domínio): edite o bloco `DADOS` e a constante `DOMINIO` no topo de `fonte/build.py`.
2. Fotos: troque `fonte/fotos/hero.jpg`, `sobre.jpg` ou `consultorio.jpg` mantendo o nome.
3. Rode:

```
cd fonte
python3 gerar_imagens.py
python3 build.py
```

4. Suba para a hospedagem os arquivos da raiz: `index.html`, a pasta `fotos/`, `og-image.jpg`, `apple-touch-icon.png` e `favicon-32.png`.

Quando trocar a imagem de compartilhamento, aumente o número em `?v=3` no `template.html` e no `build.py` para o WhatsApp buscar a versão nova.

Requisitos: Python 3 com Pillow (`pip install pillow`).
