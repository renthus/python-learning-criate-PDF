# Python Automated PDF Generator

<p>
   <img src="http://img.shields.io/static/v1?label=STATUS&message=CONCLU%C3%8DDO&color=GREEN&style=for-the-badge"/>
</p>

### Tópicos

- [Descrição do projeto](#descrição-do-projeto)

- [Funcionalidades](#funcionalidades)

- [Tecnologias utilizadas](#tecnologias-utilizadas)

- [Acesso ao projeto](#acesso-ao-projeto)

- [Abrir e executar o projeto](#abrir-e-executar-o-projeto)

- [Desenvolvedores](#desenvolvedores)

## Descrição do projeto

<p align="justify">
Projeto de automação em Python utilizando ReportLab e Pillow para geração programática de relatórios em formato PDF (padrão A4). Permite criar documentos padronizados com títulos, subtítulos, cores personalizadas, linhas divisórias e imagens incorporadas automaticamente, eliminando trabalho manual repetitivo na formatação de relatórios.
</p>

## Funcionalidades

:heavy_check_mark: `Geração automática de PDF A4:` criação de documentos padronizados via `reportlab.pdfgen.canvas` (`criar_pdf.py`).

:heavy_check_mark: `Estilização programática:` definição de fontes, tamanhos, cores, margens e alinhamento em pontos/milímetros.

:heavy_check_mark: `Inserção de imagens:` incorporação automática de imagens (`python.jpg`) nos relatórios com suporte do Pillow.

## Tecnologias utilizadas
<p>
<img align="center" alt="Renato-Python" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg">
<img align="center" alt="Renato-PyCharm" height="30" width="40" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pycharm/pycharm-original.svg">
</p>

## Acesso ao projeto

Você pode [acessar o código fonte do projeto](https://github.com/renthus/python-learning-criate-PDF).

## Abrir e executar o projeto

```bash
git clone https://github.com/renthus/python-learning-criate-PDF.git
cd python-learning-criate-PDF
python3 -m venv venv
source venv/bin/activate
pip install reportlab Pillow
python criar_pdf.py
```

## Desenvolvedores
| [<img src="https://avatars.githubusercontent.com/u/49447595?v=4" width=115><br><sub>Renato Maldonado</sub>](https://github.com/renthus)
| :---: |
