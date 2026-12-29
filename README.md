# Pixel Poetry 🍀🪸
*Where nature meets technology, and every pixel tells a story.*

## About the Project

Pixel Poetry is a personal nature photography portfolio that brings together two of my passions — technology and the art of observing nature.

As a Computer Science and Engineering undergraduate, I wanted to create something beyond a conventional photography gallery. Pixel Poetry is my attempt to transform the quiet beauty of everyday moments into an immersive digital experience through creative design, interactive web development, and visual storytelling.

Every photograph featured on this platform has been captured by me, reflecting my appreciation for the intricate details of the natural world that often go unnoticed.

## Live Website

[Explore Pixel Poetry](https://catberrie.github.io/Pixel-Poetry/)

## Key Features

- Curated nature photography collections.
- Responsive masonry-style photo gallery.
- Immersive, animated nature-inspired environments.
- Interactive Forest, Daylight, and Night themes.
- Dynamic butterflies, fireflies, and floating leaves.
- Interactive cursor effects and smooth transitions.
- Category-based filtering and image search.
- Fullscreen image viewing, zoom, and slideshow functionality.
- Photograph-inspired color palettes.
- Ambient nature sounds.
- Watermarked image downloads.
- Automated image processing using Python.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Visual design, animations, and responsive layouts |
| JavaScript | Dynamic interactions and gallery functionality |
| Python | Automated image processing |
| Pillow | Image optimization, watermarking, and color extraction |
| Git & GitHub | Version control and project management |
| GitHub Pages | Website deployment |

## Project Structure

```text
Pixel-Poetry/
├── index.html
├── photos/
│   └── download/
├── originals/
├── make_photos.py
├── .gitignore
└── README.md
```

The website is built using vanilla web technologies, without relying on external frontend frameworks.

## Running Locally

Clone the repository:

```bash
git clone https://github.com/CatBerrie/Pixel-Poetry.git
cd Pixel-Poetry
```

Start a local development server:

```bash
python3 -m http.server 8000
```

Visit `http://localhost:8000` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

## Image Processing Workflow

The project includes a Python-based utility to generate optimized web images, watermarked downloadable copies, and photograph-inspired color palettes.

1. Place the original photograph inside `originals/`.
2. Install the required dependency:

```bash
pip3 install pillow
```

3. Run the image processing script:

```bash
python3 make_photos.py
```

4. Add the generated image entry, title, and caption to the photo collection in `index.html`.

Original, unwatermarked photographs are excluded from version control to protect the original photography.

## What This Project Represents

Pixel Poetry is an ongoing exploration of the intersection between engineering and creativity. Through this project, I aim to strengthen my understanding of frontend development, user experience, visual design, automation, and performance optimization while building something that genuinely reflects my interests.

I believe technology is not only a means of solving problems but also a medium for expressing curiosity, imagination, and individuality.

## Future Development

- Enhanced three-dimensional gallery experiences.
- Time-aware and seasonal environmental transitions.
- Improved accessibility and performance.
- More immersive visual storytelling.
- Continued expansion of original photography collections.

## Behind the Lens

**Arpita Firoz (CatBerrie)**

Computer Science and Engineering Undergraduate  
Daffodil International University

Passionate about artificial intelligence, machine learning, emerging technologies, creative development, and nature photography.

[GitHub Profile](https://github.com/CatBerrie)

## Photography & Copyright

All photographs featured in Pixel Poetry are my original work. Unauthorized reproduction, redistribution, or commercial use of the photographs is prohibited without prior permission.

---

*Built with curiosity, creativity, and an appreciation for the little things in nature.*
