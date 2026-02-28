# Overview

This Project STARTERKIT is a data visualization and analysis project that uses real-world street imagery to explore cultural fashion patterns across cities and time world wide. Inspried by the meme Starterkits we aim at creating data-driven starterkits that represent various areas. By applying computer vision to open-source street images, we detect clothing types and attributes, then group common combinations into "Starterkits" (most common outfits typical for specific neighbourhoods, cities, and years). 

![items](https://github.com/j002j/dataViz/blob/main/static/assets/UI_screenshots/Screenshot%20from%202026-02-28%2016-40-34.png)


![outfits](https://github.com/j002j/dataViz/blob/main/static/assets/UI_screenshots/Screenshot%20from%202026-02-28%2016-40-47.png)

---

The project combines/uses:
- High-throughput computer vision pipeline (YOLOv8 TensorRT & Detectron2 Mask/Keypoint R-CNN) on Mapillary imagery
- Relational database modeling (SQLite WAL) to organize images, spatial metadata, and clothing anatomy constraints
- Dimensionality reduction (32D Autoencoder bottleneck + UMAP projection) to cluster garments and outfits
- Data-driven storytelling, where each Starterkit visualizes fashion trends emerging from real-world data

This project sits at the intersection of meme culture, fashion research and data visualization. We take the familiar starter kit-memes (a collage that defines a subculture through a handful of itemsand lifestyle choices) and ask what happens if you build it from actual street data instead of curated moodboards.​
Our work is inspired by:
* Starter kit memes, which compress the essence of a scene, city or stereotype into a small collage of recognizable items/lifestyle choices
* Interactive data visualization and embedding tools that use point clouds to map semantic similarity in high-dimensional spaces

Where many projects either stay in the meme space (fun but anecdotal) or in the abstract data space (precise but hard to relate to), STARTERKIT tries to bridge the two. Each dot represents a real street photo. In STARTERKITS users see both, data and an outfit/clothing item. 

Compared to existing data visualization collections or fashion dashboards that focus on charts and aggregates, our point-cloud approach foregrounds individual looks while still revealing global patterns over cities and time. 
Instead of delivering a fixed conclusion (“this is the trend” or “this is the main takeaway”), STARTERKIT gives visitors an interface and filters to explore the dataset and the fashion items. Thus they can form their own reading of the culture/subcultures: which kits define a neighbourhood and how does styles cluster,
* which items are people wearing?
* which kits define a neighbourhood
* what colours do people  from that time and space choose?
* how do these elements together create an outfits?

In short: _STARTERKIT turns everyday street fashion into structured, analyzable cultural data by blending meme logic, fashion sociology, and data science._


# Target Audience 
This project aims at taking a meme, a fun and relatable topic, to the next step and recreate it but data driven. This not only makes it an interesting accessible research topic for us coders but it should also make data driven approaches more accessible and interesting to a larger target audience. Thus this project aims at two central groups: younger generation as memes are more popular amongst them, and people interests in data and visualizations. The final visualization can be rather demanding, if people haven't been dealt with these types of visualizations. It might take some time to explore and interact with the website. 

# Inspiration and Motivation
The Main inspiration are the starerkit memes like:

<img width="490" height="495" alt="image" src="https://github.com/user-attachments/assets/d416028e-aa38-44a0-a419-069468aa0f32" />

[source](https://www.instagram.com/p/CjIG-0EKhWb/?utm_source=ig_web_copy_link&igsh=NTc4MTIwNjQ2YQ==)


<img width="587" height="578" alt="image" src="https://github.com/user-attachments/assets/5d173087-a387-4e79-a113-3fcf6be0efdd" />

[source](https://www.buzzfeed.com/briangalindo/100-memes-thatll-have-90s-kids-saying-please-take-me-back?sub=4482679_10667616&epik=dj0yJnU9aWlFTmgycDlSZi1yX25mTTllSklhTlRyZkdwWS1YdWsmcD0wJm49VGdhcU1wUHBPVTBCZzF6X0l3VVhoUSZ0PUFBQUFBR21acFdz)


# Literature, Sources and related Works 
The inspiration below show how the Data visualization was inspiring for the colour scheme and the layout. The layout follows a prominent main area for the data itself (in our case, the point cloud) with colour highlights that draw attention to the visualization and controls.  Filter panels and supporting information use more subtle tones to avoid competing for focus. For this especially Manuel Lima (2011) was inspirational. 
Conceptually, [NYC's urban Textscape](https://pudding.cool/2025/07/street-view/) and [Selfiecity](https://selfiecity.net/) were particularly influential. They both use images from the street to quantify urban aesthetics. In NYC urban text scape text on signs and in teh urban space was analysed and Selfiecity used facial poses and expressions across cities. Both projects blend algorithmic analysis with human experience/output and both let users explore images through grids, filters and metrics, making an abstract patterns (like head tilt or text density) tangible.

* [Embedding Atlas](https://apple.github.io/embedding-atlas/demo/#?1VXLrpswEP2VyuqSIiA8QrZVu+qi1e2uuooccLlujY3M5EEj/r0zBm6cbFKpyuJuEJ4Zn3PmYfvMDsL20mi2YVEYr8KIBQxkK3rgbcc2cZFnWZqVcRJmURyw6oVb6NnmzGL6wNAJ3CnanahrqRu3GRTZPnm2mgOn8BPaO2t+iQqQcntC13BtGghBnACttegrKzsys3EMWOIRdlbUsuIgeo/x6duXd18vDtyy8rYA32HUJfr7vK6M2rcaU/oxu8i012BJCio7SF2R0ZeDDiM19C5COveBWylgmAJlo/kcuLXmuJW6FqcJzs/9Ku9n1Jt6ep2ID50y4Im+KFtK+lMKVXseqlR2D8ZP6wbn1UVAuQNaNi0pKz7gzGDBzqzl9je6dtyivYeBAglLqY9GGYuu9xTiFp95LagpQlfGzcU0EB71RDC6oTgz3jRWNNjKJQuUNAY3nEgFwvHMf/+J/4xpCDU1hYJ2dt+/0M8FFUGpNkdZNwKmMsy17iuuROgW7qRoLdQUH1yOyowTamNbruQfiuUAVu72TsqwVBiRoyBGQcYNnZvQE44JDUpx1Zh5BB/WF4f/uLbch38jXVnfO3feJXFz7BYP5VD6zb26Px7VYY/kYW3+V4430etxfgmfwD01m/k5PEhx7IyFOfk0LKOijIu0LLM0SVa5y5useZ5mRZGu03gVlcEkm22iMCqSMsvKNE3yYpWv1wkVncSYPT2JSvbAlvUr9zj+BQ== )
* [nomic atlas](https://atlas.nomic.ai/data/zacrafidi/reddit-communities/map)
* [Selfiecity](https://selfiecity.net/)
* [NYC's urban Textscape](https://pudding.cool/2025/07/street-view/)
* Manuel Lima (2011): Visual Complexity: Mapping Patterns of Information (history of information and data visualization and guide to today's innovative applications). Princeton Architectural Press, New York.
* [Ren, D. etc. al. (2025): EMBEDDING ATLAS: Low-Friction, Interactive Embedding Visualization.](https://arxiv.org/pdf/2505.06386)

<img width="550" height="596" alt="image" src="https://github.com/user-attachments/assets/5084cf98-2046-4058-bb73-060de4eda74c" />

Kunal Anand, Looks del.icio.us, 2008 in Lima (2011) p. 63

<img width="455" height="456" alt="image" src="https://github.com/user-attachments/assets/c850e289-9ad5-48ae-87ed-f1bff7c38865" />

Aaron Siegel Research Chronology 2 2006 in Lima (2011) p. 107

<img width="530" height="531" alt="image" src="https://github.com/user-attachments/assets/9643d33a-3826-4499-bac6-b7876de4d02f" />

Barrett Lyon Opte Project 2003 in Lima (2011) p. 119

 