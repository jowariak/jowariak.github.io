---
title: 'FOCUS on Contamination: Geospatial Foundation Models and Hydrology-Informed Decision-Focused Learning for PFAs'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
- admin
- Alexa Friedman
- Sydney Evans
- Rachel Klein
- Runzi Wang
- Katherine E. Manz
- Kaley Beins
- David Q. Andrews
- Elizabeth Bondi-Kelly

# Author notes (optional)
#author_notes:
 # - 'Equal contribution'
  #- 'Equal contribution'

date: '2026-12-09T00:00:00Z'

# Schedule page publish date (NOT publication's date).
#publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: 'In *AAAI Conference on Artificial Intelligence (AAAI 2027), AI for Social Impact (AISI) Track*. Previously presented at *ICLR 2026 Workshop on Machine Learning for Remote Sensing* (Spotlight Oral, Best Paper Award).'
publication_short: '*AAAI 2027 (AISI Track)* | *ICLR 2026 ML4RS Workshop — Best Paper Award & Spotlight Oral*'

abstract: >-
  Per- and polyfluoroalkyl substances (PFAS), or "forever chemicals," are industrial contaminants linked to cancer, liver damage, and developmental harm, which persist in the environment, humans, and animals. Due to this bioaccumulation, fish consumption is a major exposure route for humans. State agencies issue advisories for safe fish consumption, but the PFAS monitoring these rely on is costly, leaving data sparse and advisories slow to update. Meanwhile, geospatial data on land cover, hydrology, and industrial activity—the same factors that drive where PFAS spread—are relatively cheap and widely available. We introduce FOCUS (Framework for Environmental Contamination Under Sparse Supervision), a geospatial deep learning framework trained and evaluated on U.S. monitoring data to predict PFAS contamination and optimize fish-consumption advisories using widely available environmental data. FOCUS contributes (i) a newly released, multi-channel environmental raster (image) corpus, (ii) the first geospatial foundation model tailored to PFAS, so its representations capture contamination spread rather than generic land-surface appearance; (iii) a noise-aware, hydrology-informed segmentation objective that expands sparse supervision and reweights by reliability; and (iv) a decision-focused advisory head with attention that is biased by hydrologic flow topology, trained end-to-end against fish-consumption decision quality. Across classical baselines, generic Earth observation models, and ablations, FOCUS consistently improves both PFAS prediction and advisory quality across multiple years and held-out regions. Co-developed with environmental agencies, nonprofits, and water-quality researchers, and deployed publicly, FOCUS delivers screening-level PFAS guidance where physical models and monitoring data are scarce.

# Summary. An optional shortened abstract.
#summary: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis posuere tellus ac convallis placerat. Proin tincidunt magna sed ex sollicitudin condimentum.

tags:
- Geospatial machine learning

- Environmental contamination mapping

- Noise-aware learning

- Weakly supervised segmentation

- Structured label noise

- Physics-guided machine learning

- Hydrology-informed modeling

- PFAS contamination

- Environmental health monitoring

- Uncertainty-aware prediction

# Display this page in the Featured widget?
featured: True

# Standard identifiers for auto-linking
hugoblox:
  ids:
    doi: 10.48550/arXiv.2502.14894

# Custom links
links:
  - type: pdf
    url: https://github.com/jowariak/jowariak.github.io/blob/main/content/publications/FOCUS_on_Contamination/paper.pdf
  - type: project
    url: "https://jowariak.github.io/FOCUS-AAAI-2027/"
 # - type: code
  #  url: https://github.com/HugoBlox/hugo-blox-builder
 # - type: dataset
  #  url: https://github.com/HugoBlox/hugo-blox-builder
 # - type: slides
  #  url: https://www.slideshare.net/
 # - type: source
  #  url: https://github.com/HugoBlox/hugo-blox-builder
  #- type: video
  #  url: https://youtube.com

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
#  caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
#projects:
 # - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
#slides: ""
---
