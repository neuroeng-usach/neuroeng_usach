---
title: Personas
date: 2022-10-24

type: landing

sections:
  - block: people
    content:
      title: Conoce al Equipo
      user_groups:
          - Principal Investigators
          - Research Assistants
          - Grad Students
          - Administration
          - Visitors
      sort_by: Params.last_name
      sort_ascending: true
    design:
      show_interests: true
      show_role: true
      show_social: true
      show_organizations: true

  - block: markdown
    content:
      title: Colaboradores en el Mundo
      text: |
        {{< collaborators_map >}}
    design:
      columns: '1'
---
