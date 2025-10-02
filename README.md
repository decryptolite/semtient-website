<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sentient AGI – Open-Source AGI Network</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: #fdfdfd;
      color: #222;
      line-height: 1.6;
      overflow-x: hidden;
    }
    #splash-screen {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: linear-gradient(135deg, #ff4f81, #6a00f4);
      display: flex;
      justify-content: center;
      align-items: center;
      z-index: 10000;
      flex-direction: column;
      text-align: center;
    }

    .splash-logo {
      width: 180px;
      opacity: 0;
      transform: scale(0.7);
      animation: fadeInScale 2s ease forwards;
    }

    .last {
      color: white;
      gap: 10px;
      margin-top: 70px;
      display: flex;
    }

    .last small a {
      color: #fff;
      text-decoration: underline;
      padding-bottom: 10px;
    }

    .img2 {
      width: 40px;
      border-radius: 50%;
      
    }

    @keyframes fadeInScale {
      to {
        opacity: 1;
        transform: scale(1);
      }
    }

   
    .navbar {
      position: sticky;
      top: 0;
      background: white;
      display: flex;
      justify-content: center;
      padding: 1rem;
      box-shadow: 0 3px 10px rgba(0,0,0,0.1);
      z-index: 500;
    }

    .navbar ul {
      list-style: none;
      display: flex;
      gap: 20px;
      flex-wrap: wrap;
    }

    .navbar ul li a {
      text-decoration: none;
      color: #333;
      font-weight: bold;
      transition: color 0.3s ease;
    }

    .navbar ul li a:hover {
      color: #ff4f81;
    }
    .hero-section {
      height: 100vh;
      background: linear-gradient(to right, #6a00f4, #ff4f81);
      color: white;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 0 20px;
    }

    .hero-section h1 {
      font-size: 3rem;
      margin-bottom: 20px;
      animation: fadeInDown 1.5s ease;
    }

    .hero-section p {
      font-size: 1.2rem;
      margin-bottom: 30px;
      max-width: 800px;
      animation: fadeInUp 2s ease;
    }

    .hero-section button,
    .hero-section .hero-link {
      margin: 10px;
      padding: 12px 25px;
      border: none;
      border-radius: 25px;
      font-size: 1rem;
      font-weight: bold;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    .hero-section button {
      background: white;
      color: #6a00f4;
    }

    .hero-section button:hover {
      background: #ff4f81;
      color: white;
      transform: scale(1.05);
    }

    .hero-section .hero-link {
      text-decoration: none;
      background: #222;
      color: white;
      display: inline-block;
    }

    .hero-section .hero-link:hover {
      background: white;
      color: #222;
      transform: scale(1.05);
    }

    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-50px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(50px); }
      to { opacity: 1; transform: translateY(0); }
    }
    section {
      padding: 80px 20px;
      max-width: 1100px;
      margin: auto;
    }

    section h2 {
      font-size: 2.5rem;
      margin-bottom: 20px;
      color: #6a00f4;
    }

    section p {
      font-size: 1.1rem;
      color: #444;
    }

    a {
      color: #6a00f4;
      font-weight: bold;
      text-decoration: none;
    }
    a:hover { text-decoration: underline; }


    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .card {
      background: white;
      border-radius: 15px;
      padding: 20px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .card:hover {
      transform: translateY(-8px) scale(1.03);
      box-shadow: 0 8px 25px rgba(0,0,0,0.2);
    }

    
    .parallax-section {
      background: url('sentient-logo.jpg') center/cover fixed;
      color: white;
      padding: 120px 20px;
      border-radius: 15px;
      backdrop-filter: blur(4px);
      text-align: center;
    }
    .extra-card {
      background: #fafafa;
      border: 2px solid #eee;
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 20px;
      transition: 0.3s ease;
    }

    .extra-card:hover {
      border-color: #6a00f4;
      transform: translateY(-5px);
    }

    .fade-in {
      opacity: 0;
      transform: translateY(40px);
      transition: all 1s ease;
    }
    .fade-in.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 768px) {
      .hero-section h1 { font-size: 2rem; }
      .hero-section p { font-size: 1rem; }
    }
  </style>
</head>
<body>
  <div id="splash-screen">
    <img src="sentient3].jpg" alt="Sentient AGI Logo" class="splash-logo">
    <div class="last">
      <small>Made with ❤️ by <a href="https://x.com/Oxvague_" target="_blank">Oxvague_</a></small>
      <img src="vague.jpg" class="img2">
    </div>
  </div>

  <header>
    <nav class="navbar">
      <ul>
        <li><a href="#hero">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#models">Models & Projects</a></li>
        <li><a href="#vision">Vision</a></li>
        <li><a href="#partnerships">Partnerships</a></li>
        <li><a href="#extra">Learn More</a></li>
      </ul>
    </nav>
  </header>

  <section id="hero" class="hero-section">
    <h1>Welcome to Sentient AGI</h1>
    <p>Sentient is building the world’s largest open-source AGI network, ensuring Artificial General Intelligence is community-driven, decentralized, and aligned with human values like freedom and innovation.</p>
    <a href="https://chat.sentient.xyz/" target="_blank" class="hero-link">Try Sentient Chat →</a>
  </section>

  <section id="about" class="fade-in">
    <h2>About Sentient AGI</h2>
    <p>Founded in 2024 by Sandeep Nailwal (Polygon co-founder), Himanshu Tyagi, Pramod Viswanath, and Sensys, Sentient AGI is a non-profit AI research organization dedicated to creating an open AGI economy. With $85M in seed funding from Founders Fund, Pantera Capital, Framework Ventures, and others, Sentient has attracted over 2 million waitlist users and minted 650,000+ NFTs for its Dobby model. Our mission is to democratize AGI through open-source collaboration, leveraging blockchain, AI, and verifiable compute to ensure models are community-built, owned, and aligned with values like personal freedom and ethical use.</p>
    <ul class="about-list">
      <li><strong>Founded:</strong> 2024</li>
      <li><strong>Team:</strong> Sandeep Nailwal, Himanshu Tyagi, Pramod Viswanath, Sensys</li>
      <li><strong>Funding:</strong> $85M (Founders Fund, Pantera Capital, Framework Ventures, etc.)</li>
      <li><strong>Community:</strong> 2M+ waitlist users,</li>
      <li><strong>Key  model Products:</strong> The GRID, Sentient Chat, Dobby, ODS, ROMA, OML Framework</li>
    </ul>
    <a href="https://sentient.foundation/" target="_blank">Official Website →</a>
    <a href="https://twitter.com/SentientAGI" target="_blank">@SentientAGI on X →</a>
    <a href="https://blog.sentient.xyz/" target="_blank">Sentient Blog →</a>
  </section>

  <section id="models" class="grid-section fade-in">
    <h2>Our Models & Projects</h2>
    <p>Sentient’s open-source ecosystem, hosted on <a href="https://github.com/sentient-agi" target="_blank">GitHub</a> and <a href="https://huggingface.co/SentientAGI" target="_blank">Hugging Face</a>, powers a decentralized AGI network. Our models emphasize Open, Monetizable, Loyal (OML) principles, ensuring accessibility, creator revenue, and ethical alignment.</p>
    <div class="grid">
      <div class="card">
        <h3>The GRID</h3>
        <p>The Global Research and Intelligence Directory (GRID) is Sentient’s decentralized AGI network, launched in August 2025. It integrates 50+ AI agents, 50+ data sources, 6+ models, and 10+ compute providers across Web2/Web3/blockchains (Base, Polygon, Arbitrum, etc.).</p>
      </div>
      <div class="card">
        <h3>Dobby</h3>
        <p>Dobby is Sentient’s open-source LLM family, fine-tuned from Llama-3.3-70B-Instruct with 2M+ community inputs to embed human-like values.</p>
      </div>
      <div class="card">
        <h3>Open Deep Search (ODS)</h3>
        <p>ODS is a SOTA open-source search framework for AI agents, outperforming Perplexity on benchmarks.</p>
      </div>
      <div class="card">
        <h3>Recursive Open Meta Agent (ROMA)</h3>
        <p>ROMA is a multi-agent framework that breaks complex queries into subtasks for efficiency.</p>
      </div>
      <div class="card">
        <h3>Sentient Chat</h3>
        <p>Sentient Chat is the UI for the GRID, coordinating agents and models for on-chain analysis and planning.</p>
      </div>
      <div class="card">
        <h3>OML & Fingerprinting</h3>
        <p>The Open, Monetizable, Loyal framework enables verifiable model ownership and monetization without closing source.</p>
      </div>
      <div class="card">
        <h3>Sentient x KGeN Model</h3>
        <p>A gaming-focused LLM trained on 300M+ attributes from 13M gamers.</p>
      </div>
    </div>
  </section>

  
  <section id="partnerships" class="fade-in">
    <h2>Partnerships & Ecosystem</h2>
    <p>Sentient collaborates with 110+ partners across Web2/Web3 to build a decentralized AGI ecosystem.</p>
    <div class="grid">
      <div class="card">
        <h3>Data Consortium</h3>
        <p>50+ providers supply high-fidelity datasets for Sentient workflows.</p>
      </div>
      <div class="card">
        <h3>Verifiable Compute Consortium</h3>
        <p>Launched May 2025 with Phala Network, Lit Protocol, Nillion, and Lagrange.</p>
      </div>
      <div class="card">
        <h3>Model & Infrastructure Partners</h3>
        <p>Partners like 0G Labs, Tria, Spheron, and KGeN support scalability.</p>
      </div>
      <div class="card">
        <h3>Community & Events</h3>
        <p>Sidekick Labs, Autonolas, and Open AGI Summit drive community growth.</p>
      </div>
      <div class="card">
        <h3>Agents</h3>
        <p>50+ specialized AI agents power the GRID with modular workflows.</p>
      </div>
    </div>
  </section>

  <section id="vision" class="parallax-section fade-in">
    <h2>Vision & Future</h2>
    <p>Sentient envisions a decentralized AGI ecosystem where communities build, own, and control AI.</p>
  </section>

  <section id="extra" class="extra-section fade-in">
    <h2>Deep Dive into Technology</h2>
    <div class="extra-card">
      <h3>The GRID</h3>
      <p>The GRID orchestrates 50+ agents, 50+ data sources, and 10+ compute providers.</p>
    </div>
    <div class="extra-card">
      <h3>Dobby</h3>
      <p>Dobby’s LLM family is fine-tuned for human-like values with 2M+ inputs.</p>
    </div>
    <div class="extra-card">
      <h3>Open Deep Search (ODS)</h3>
      <p>ODS delivers SOTA search for AI agents, outperforming proprietary systems.</p>
    </div>
  </section>

  <script>
    window.addEventListener("load", () => {
      const splash = document.getElementById("splash-screen");
      setTimeout(() => {
        splash.style.opacity = "0";
        splash.style.transition = "opacity 1s ease";
        setTimeout(() => splash.style.display = "none", 1000);
      }, 3000);
    });

   
    const faders = document.querySelectorAll('.fade-in');
    const appearOptions = { threshold: 0.2, rootMargin: "0px 0px -50px 0px" };
    const appearOnScroll = new IntersectionObserver((entries, observer) => {
      entries.forEach(entry => {
        if (!entry.isIntersecting) return;
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      });
    }, appearOptions);
    faders.forEach(fader => appearOnScroll.observe(fader));
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function(e) {
        e.preventDefault();
        document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
      });
    });
  </script>
</body>
</html>
