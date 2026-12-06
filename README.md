

05/12/2026 14:30h
------------------

POR MANOEL LEONARDO METELIS FLORINDO


- CONVERSÃO DO PDF DA BIBLIA SAGRADA NVT PARA XML 
- PADRONIZAÇÃO PARA INSERÇÃO NO PROJETO WEB BIBLIA ON-LINE 
CRIADO NESTA MESMA DATA

- FEITO COM O APLICATIVO DO CODEX

- TEMPO DE TRABALHO

1 hora e 25 minutos de tempo decorrido ontem, 5/12 — das 13h50 às 15h15 (horário de Manaus).

==============================================================================================

# Conversão do PDF da Bíblia NVT para XML

## Fonte

Bíblia Sagrada — Nova Versão Transformadora (NVT), edição 2016, em PDF.

## Escopo

A conversão extrai somente o conteúdo bíblico, de Gênesis 1:1 até Apocalipse 22:21. Capa, índice, cabeçalhos, rodapés, títulos editoriais de seção e materiais fora do texto bíblico foram excluídos.

## Método e estrutura

A extração foi feita com Python e pdfplumber, usando a posição dos marcadores de versículo no PDF para separá-los e preservar a sequência. O XML usa UTF-8 e organiza o conteúdo em livros, capítulos e versículos, com numeração em atributos.

~~~xml
<bible>
  <book name="Gênesis" abbrev="gn" chapters="50">
    <c n="1">
      <v n="1">Texto do versículo</v>
    </c>
  </book>
</bible>
~~~

## Validação registrada

- XML bem-formado.
- 66 livros, 1.189 capítulos e 31.104 versículos.
- Numeração sequencial dos capítulos e versículos.
- Primeiro versículo: Gênesis 1:1.
- Último versículo: Apocalipse 22:21.
- 1 João tem cinco capítulos.