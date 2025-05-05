<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trending Memes World</title>
  <style>
    body {
      margin: 0;
      font-family: 'Comic Sans MS', cursive, sans-serif;
      background: linear-gradient(135deg, #ff6ec4, #7873f5);
      color: white;
      animation: backgroundShift 20s infinite alternate;
    }

    @keyframes backgroundShift {
      0% { background: linear-gradient(135deg, #ff6ec4, #7873f5); }
      50% { background: linear-gradient(135deg, #42e695, #3bb2b8); }
      100% { background: linear-gradient(135deg, #ffcc70, #ff6ec4); }
    }

    header {
      text-align: center;
      padding: 3rem 1rem;
    }

    header h1 {
      font-size: 3rem;
      animation: bounce 2s infinite;
    }

    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }

    .tagline {
      font-size: 1.5rem;
      margin-top: 0.5rem;
      animation: fadeIn 3s ease-in;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .section {
      padding: 2rem;
      background: rgba(255, 255, 255, 0.1);
      margin: 1rem;
      border-radius: 20px;
    }

    h2 {
      text-align: center;
      color: #ffde59;
    }

    ul {
      list-style: none;
      padding: 0;
      text-align: center;
    }

    ul li {
      padding: 0.5rem 0;
    }

    .btn {
      display: inline-block;
      background: #00ffe5;
      color: #000;
      padding: 1rem 2rem;
      margin-top: 1rem;
      border-radius: 30px;
      text-decoration: none;
      font-weight: bold;
      transition: background 0.3s ease;
    }

    .btn:hover {
      background: #00c3a5;
    }

    footer {
      text-align: center;
      padding: 2rem;
      font-size: 0.9rem;
      opacity: 0.8;
    }
  </style>
</head>
<body>
  <header>
    <h1>Trending Memes World</h1>
    <p class="tagline">Laugh. Scroll. Repeat.</p>
    <a class="btn" href="https://www.youtube.com/@trending-memesworld" target="_blank">Subscribe on YouTube</a>
  </header>

  <div class="section">
    <h2>About Us</h2>
    <p>Welcome to the wild side of the internet! We deliver the funniest, cringiest, and most viral memes daily. If it’s trending, it’s here!</p>
  </div>

  <div class="section">
    <h2>Latest Uploads</h2>
    <ul>
      <li>When Wi-Fi dies at 1% battery...</li>
      <li>This cat just ended someone’s career</li>
      <li>GEN Z moments that broke the internet</li>
    </ul>
  </div>

  <div class="section">
    <h2>Popular Playlists</h2>
    <ul>
      <li>Ultimate Meme Compilations</li>
      <li>Trending TikTok Reactions</li>
      <li>Fails & Funny Moments</li>
    </ul>
  </div>

  <div class="section">
    <h2>Follow & Contact</h2>
    <p>Instagram | Twitter | TikTok</p>
    <p>Email us for collabs or meme submissions</p>
  </div>

  <footer>
    &copy; 2025 Trending Memes World. All rights reserved.
  </footer>
</body>
</html>