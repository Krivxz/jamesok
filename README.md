<!doctype html>
<html lang="en" data-bs-theme="dark">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Welcome to AUB</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <style>
      body {
        min-height: 100vh;
        background: radial-gradient(circle at top left, #1e1b4b, #0f172a 50%, #020617 100%);
        color: #f8fafc;
        font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
        display: flex;
        flex-direction: column;
      }

      /* Glassmorphism Navbar */
      .navbar-custom {
        background: rgba(15, 23, 42, 0.78);
        -webkit-backdrop-filter: blur(12px);
        backdrop-filter: blur(12px);
        border-bottom: 1px solid rgba(148, 163, 184, 0.15);
      }

      .navbar-brand {
        font-weight: 800;
        letter-spacing: 1px;
        background: linear-gradient(90deg, #38bdf8, #a78bfa);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
      }

      /* Hero Title */
      .hero-title {
        font-size: clamp(2.5rem, 5vw, 4.2rem);
        font-weight: 800;
        background: linear-gradient(90deg, #38bdf8, #818cf8, #c084fc);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
      }

      .hero-subtitle {
        color: #94a3b8;
        max-width: 600px;
        margin: 0 auto;
      }

      /* Aligned Media Cards */
      .media-card {
        background: rgba(30, 41, 59, 0.55);
        border: 1px solid rgba(148, 163, 184, 0.2);
        border-radius: 1rem;
        overflow: hidden;
        height: 420px;
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.45);
        transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
      }

      .media-card:hover {
        transform: translateY(-6px);
        border-color: rgba(56, 189, 248, 0.65);
        box-shadow: 0 24px 48px rgba(56, 189, 248, 0.15);
      }

      .media-card video,
      .media-card img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
      }

      /* Info & Spotify Cards */
      .info-card {
        background: rgba(30, 41, 59, 0.45);
        border: 1px solid rgba(148, 163, 184, 0.15);
        border-radius: 1rem;
        transition: transform 0.25s ease, border-color 0.25s ease;
      }

      .info-card:hover {
        transform: translateY(-4px);
        border-color: rgba(167, 139, 250, 0.5);
      }

      .spotify-embed {
        border: 0;
        border-radius: 12px;
        width: 100%;
        height: 352px;
      }

      /* Footer */
      footer {
        margin-top: auto;
        background: rgba(2, 6, 23, 0.7);
        border-top: 1px solid rgba(148, 163, 184, 0.15);
        color: #94a3b8;
      }
    </style>
  </head>
  <body>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-custom sticky-top">
      <div class="container">
        <a class="navbar-brand" href="#">AUB</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
              <a class="nav-link active" aria-current="page" href="#">Home</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#highlights">Highlights</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#playlists">Playlists</a>
            </li>
            <li class="nav-item dropdown">
              <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                Explore
              </a>
              <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="#media">Media Gallery</a></li>
                <li><a class="dropdown-item" href="#playlists">Spotify Playlists</a></li>
                <li><a class="dropdown-item" href="#highlights">About</a></li>
                <li><hr class="dropdown-divider"></li>
                <li><a class="dropdown-item" href="https://krivxz.github.io/homeworkers/" target="_blank" rel="noopener noreferrer">Portfolio</a></li>
              </ul>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="https://krivxz.github.io/homeworkers/" target="_blank" rel="noopener noreferrer">Contact ME</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="https://www.youtube.com/watch?v=XmkEppXe6ug" target="_blank" rel="noopener noreferrer">MUSIC</a>
            </li>
          </ul>
          <form class="d-flex" role="search" onsubmit="handleSearch(event)">
            <input id="searchInput" class="form-control me-2" type="search" placeholder="Search" aria-label="Search">
            <button class="btn btn-outline-info" type="submit">Search</button>
          </form>
        </div>
      </div>
    </nav>

    <!-- Main Content -->
    <main class="container py-5">
      <!-- Hero Section -->
      <div class="text-center mb-5">
        <span class="badge rounded-pill text-bg-dark border border-info-subtle px-3 py-2 mb-3 text-info">
          Official Showcase
        </span>
        <h1 class="hero-title mb-3">Welcome to AUB</h1>
        <p class="hero-subtitle fs-5 mb-4">
          Explore the visuals, music, and projects all in one place with a clean, modern experience.
        </p>
        <div class="d-flex justify-content-center gap-3 flex-wrap">
          <a href="https://krivxz.github.io/homeworkers/" target="_blank" rel="noopener noreferrer" class="btn btn-info px-4 py-2 fw-semibold">
            Contact Me
          </a>
          <a href="#playlists" class="btn btn-outline-light px-4 py-2">
            Listen on Spotify
          </a>
        </div>
      </div>

      <!-- Aligned Video / GIF & Photo -->
      <header id="media" class="row g-4 justify-content-center align-items-stretch mb-5">
        <div class="col-md-6">
          <div class="media-card">
            <video autoplay loop muted playsinline>
              <source src="19305.mp4" type="video/mp4">
              Your browser does not support the video tag.
            </video>
          </div>
        </div>
        <div class="col-md-6">
          <div class="media-card">
            <img src="aub.jpg" alt="AUB">
          </div>
        </div>
      </header>

      <!-- Combined Spotify Playlists -->
      <section id="playlists" class="mb-5">
        <div class="row g-4">
          <div class="col-md-6">
            <div class="info-card p-3 p-md-4 h-100">
              <h2 class="h5 text-info mb-3">Playlist 1</h2>
              <iframe
                class="spotify-embed"
                title="AUB Spotify Playlist 1"
                src="https://open.spotify.com/embed/playlist/0Qv3y9F9jPhXVoDxyyziyS?utm_source=generator&theme=0"
                allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                loading="lazy">
              </iframe>
            </div>
          </div>
          <div class="col-md-6">
            <div class="info-card p-3 p-md-4 h-100">
              <h2 class="h5 text-info mb-3">Playlist 2</h2>
              <iframe
                class="spotify-embed"
                title="AUB Spotify Playlist 2"
                src="https://open.spotify.com/embed/playlist/1b0MpdRlrN0PgJ5Txo2pzM?utm_source=generator&theme=0"
                allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                loading="lazy">
              </iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="row g-4 pt-3">
        <div class="col-md-4">
          <div class="info-card p-4 h-100">
            <h3 class="h5 text-info mb-2">Motion & Visuals</h3>
            <p class="text-secondary mb-0">
              Your looping video and featured photo are locked to the exact same height and scale smoothly on any screen.
            </p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="info-card p-4 h-100">
            <h3 class="h5 text-info mb-2">Music & Vibes</h3>
            <p class="text-secondary mb-0">
              Stream both embedded Spotify playlists directly on the page or jump out to YouTube anytime.
            </p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="info-card p-4 h-100">
            <h3 class="h5 text-info mb-2">Get in Touch</h3>
            <p class="text-secondary mb-0">
              Head over to the Contact Me page to check out more work or reach out directly.
            </p>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-4 mt-5">
      <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center gap-2">
        <small>&copy; 2026 AUB. All rights reserved.</small>
        <div class="d-flex gap-3">
          <a href="#" class="text-secondary text-decoration-none">Home</a>
          <a href="#playlists" class="text-secondary text-decoration-none">Playlists</a>
          <a href="https://krivxz.github.io/homeworkers/" target="_blank" rel="noopener noreferrer" class="text-secondary text-decoration-none">Contact</a>
        </div>
      </div>
    </footer>

    <script>
      function handleSearch(event) {
        event.preventDefault();
        const query = document.getElementById('searchInput').value.trim();
        if (query) {
          alert('You searched for: ' + query);
        }
      }
    </script>
  </body>
</html>
