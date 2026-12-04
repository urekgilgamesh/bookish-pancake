<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>life of souls</title>
<style>
  :root {
    --night: #14122b;
    --deep: #1d1a40;
    --mist: #e9e6ff;
    --glow: #9fe8d6;
    --ember: #ffb86b;
    --line: rgba(233, 230, 255, 0.18);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    display: flex;
    min-height: 100vh;
    background: var(--night);
    color: var(--mist);
    font-family: Georgia, "Times New Roman", serif;
    line-height: 1.7;
  }

  /* Sidebar */
  .sidebar {
    position: sticky;
    top: 0;
    height: 100vh;
    width: 220px;
    flex-shrink: 0;
    padding: 2rem 1.5rem;
    background: var(--deep);
    border-right: 1px solid var(--line);
  }
  .sidebar h2 {
    font-size: 1.3rem;
    font-weight: normal;
    font-style: italic;
    color: var(--glow);
    margin-bottom: 2rem;
  }
  .sidebar a {
    display: block;
    padding: 0.6rem 0;
    color: var(--mist);
    text-decoration: none;
    border-bottom: 1px solid var(--line);
  }
  .sidebar a:hover, .sidebar a:focus-visible { color: var(--ember); outline: none; }

  /* Main */
  main { flex: 1; min-width: 0; }
  section { padding: 5rem 3rem; max-width: 760px; }

  .hero {
    min-height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    background: radial-gradient(circle at 70% 30%, rgba(159, 232, 214, 0.18), transparent 55%);
    max-width: none;
  }
  .hero h1 {
    font-size: clamp(3rem, 9vw, 6.5rem);
    font-weight: normal;
    line-height: 1.05;
    letter-spacing: -0.02em;
  }
  .hero p { margin-top: 1.5rem; font-size: 1.3rem; max-width: 34ch; color: var(--glow); }
  .orb {
    width: 90px; height: 90px; margin-top: 2.5rem; border-radius: 50%;
    background: radial-gradient(circle at 35% 35%, #fff, var(--glow) 45%, transparent 72%);
    animation: float 5s ease-in-out infinite;
  }
  @keyframes float { 50% { transform: translateY(-18px); } }

  h2.title { font-size: 2rem; font-weight: normal; margin-bottom: 1rem; color: var(--ember); }
  section p { margin-bottom: 1rem; max-width: 62ch; }
  ul.facts { list-style: none; margin-top: 1rem; }
  ul.facts li { padding: 0.9rem 0; border-top: 1px solid var(--line); }
  ul.facts strong { color: var(--glow); font-weight: normal; font-style: italic; }

  #about { background: var(--deep); max-width: none; border-top: 1px solid var(--line); }
  #about h2 { color: var(--glow); }
  #about p { font-size: 1.4rem; max-width: 30ch; }

  footer { padding: 2rem 3rem; color: rgba(233, 230, 255, 0.5); font-size: 0.9rem; }

  @media (max-width: 700px) {
    body { flex-direction: column; }
    .sidebar { position: static; width: 100%; height: auto; padding: 1rem 1.5rem; border-right: 0; border-bottom: 1px solid var(--line); }
    .sidebar h2 { margin-bottom: 0.5rem; }
    .sidebar a { display: inline-block; margin-right: 1rem; border: 0; }
    section { padding: 3rem 1.5rem; }
  }
  @media (prefers-reduced-motion: reduce) { .orb { animation: none; } html { scroll-behavior: auto; } }
</style>
</head>
<body>

<nav class="sidebar">
  <h2>life of souls</h2>
  <a href="#home">Home</a>
  <a href="#what">What is a soul?</a>
  <a href="#beliefs">Around the world</a>
  <a href="#about">About</a>
</nav>

<main>
  <section class="hero" id="home">
    <h1>You are more than your body.</h1>
    <p>Maybe. Let's talk about the oldest question there is.</p>
    <div class="orb" aria-hidden="true"></div>
  </section>

  <section id="what">
    <h2 class="title">What is a soul?</h2>
    <p>A soul is the part of you that people have long believed lives beneath the skin: your awareness, your character, the "you" that stays you even as your cells are replaced over the years.</p>
    <p>Science hasn't found one. Philosophy hasn't stopped arguing about it. Almost every culture in history has had a word for it anyway.</p>
  </section>

  <section id="beliefs">
    <h2 class="title">Around the world</h2>
    <ul class="facts">
      <li><strong>Ancient Egypt:</strong> a person had several souls, including the <em>ka</em> (life force) and the <em>ba</em> (personality).</li>
      <li><strong>Hinduism:</strong> the <em>atman</em> is the eternal self, reborn again and again until it is free.</li>
      <li><strong>Buddhism:</strong> teaches <em>anatta</em>, the idea that there is no fixed, unchanging self at all.</li>
      <li><strong>Greek philosophy:</strong> Plato saw the soul as immortal and separate from the body.</li>
      <li><strong>Abrahamic faiths:</strong> the soul is a gift from God that continues after death.</li>
    </ul>
  </section>

  <section id="about">
    <h2 class="title">About</h2>
    <p>What are you here for....</p>
    <p>Its a website about souls duh...</p>
  </section>

  <footer>life of souls</footer>
</main>

</body>
</html>
