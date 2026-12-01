---
title:
date: 2022-10-24
type: landing

sections:
  - block: hero
    content:
      title: |
        NeuroEng@Usach
      image:
        filename: tes.png
      text: |
        <br>

        El objetivo del Grupo de Neuroingeniería de la Usach es aplicar herramientas y análisis de ingeniería para comprender el funcionamiento del sistema nervioso, y contribuir al entendimiento y mejoramiento de las neurotecnologías.

  - block: tag_cloud
    content:
      title: Temas Populares
      subtitle:
      taxonomy: tags
      count: 20
    design:
      font_size_min: 0.7
      font_size_max: 2.0

  - block: collection
    content:
      title: Últimas Noticias
      subtitle:
      text:
      count: 3
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: compact
      columns: '2'

  - block: collection
    content:
      title: Preprints Recientes
      text: ""
      count: 3
      filters:
        folders:
          - publication
        publication_type: "article"
    design:
      view: citation
      columns: '2'

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="Conoce al equipo →" %}}
    design:
      columns: '1'

---
