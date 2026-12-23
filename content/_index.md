---
# Leave the homepage title empty to use the site title
title: ""
date: 2025-07-23
type: landing

design:
  # Default section spacing
  spacing: "6rem"

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      # Hidden until the new CV is ready: add the PDF to `static/uploads/`, then uncomment.
      # button:
      #   text: Download CV
      #   url: /uploads/CV_Israa.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          # Add your image background to `assets/media/`.
          filename: backg.svg
          filters:
            brightness: 1.0
          size: cover
          position: center
          parallax: false
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        I am a telecom research engineer with expertise in radio resource management for cellular systems, wake-up radios for sensor networks, power consumption modeling in 4G and 5G radio access networks (RANs), and emerging technologies as massive MIMO, millimeter-wave communications, and reconfigurable intelligent surfaces.
        
        I am passionate about RAN standardization efforts and the development of innovative technologies that drive progress in the telecommunications field.
        
        🚀 Always happy to exchange ideas and explore collaborations — feel free to reach out!      

    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publication
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: Publications
      text: ""
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: My PhD Defense
      filters:
        folders:
          - event
    design:
      view: article-grid
      columns: 1

---
