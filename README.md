# OpenDAB

OpenDAB is an open-source web-based music player powered by the DAB Music Player API.  
It aims to offer a clean, fast, and user-friendly interface for streaming, exploring, and managing music.  
Contributions are welcome from developers, designers, and music lovers.

---

## Features

- Responsive web interface  
- Browse artists, albums, tracks, and playlists via the DAB API  
- Play tracks directly in the browser  
- Search functionality for artists, albums, tracks  
- Community-driven development and open to contributions  
- Easy to self-host and customize  

---

## DAB API Reference

OpenDAB uses the DAB Music Player API. The documentation is available at:  
[DAB API Docs](https://sixnine-dotdev.github.io/dab-api-docs/)  

Some of the key endpoints include:

| Endpoint               | Purpose                                           |
|------------------------|---------------------------------------------------|
| `GET /artists`         | List all artists                                  |
| `GET /artists/{id}`    | Fetch details for a specific artist              |
| `GET /albums`          | List all albums                                   |
| `GET /albums/{id}`     | Fetch album details (e.g. tracks, cover art)      |
| `GET /tracks/{id}`     | Fetch details for a specific track (stream URL)   |
| `GET /search`          | Search across artists, albums, tracks             |

---

## Getting Started

### Prerequisites

- Node.js (>= 18)  
- npm or yarn package manager  


## Architecture

- Frontend: Web application (React / Vue / Svelte / other )  
- API layer: consumes the DAB Music Player API for data (artists, albums, tracks, search)  
- Audio streaming directly via URLs provided by the API  

---

## Contributing

We welcome contributions from everyone. To contribute:

1. Fork the repository  
2. Create a branch for your feature or fix (`git checkout -b feature-name`)  
3. Make your changes  
4. Add or update tests where relevant  
5. Commit your changes (`git commit -m "Describe your changes"`)  
6. Push the branch (`git push origin feature-name`)  
7. Open a pull request  

Please follow consistent code style (use linting, formatting, etc.), write clear commit messages, and reference any related issue in pull requests.

---

## License

OpenDAB is released under the MIT License.  
You are free to use, modify, and distribute this project as long as you include the license notice.

---

## Roadmap

We are starting completely from scratch. Nothing has been coded yet.  
The roadmap is simple: **start building right now**.  

Planned steps:
- Set up project structure  
- Build the frontend UI  
- Connect to the DAB API  
- Implement search, browsing, and playback features  
- Add playlists and user features later  

Everyone is encouraged to contribute at any stage. Let's build this together.  

---

## Acknowledgements

- DAB Music Player API (https://sixnine-dotdev.github.io/dab-api-docs/)  
- Open source community for inspiration and contributions  
