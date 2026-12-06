
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hennry Malelak | AI Researcher</title>
<meta name="description" content="Hennry Malelak - AI Researcher, Independent AI Model Developer, and Machine Learning Researcher.">
<style>
:root {
  --bg: #0b1120;
  --panel: #131e30;
  --text: #e8eef8;
  --muted: #9baac0;
  --accent: #60a5fa;
  --border: #25344a;
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: Inter, Arial, sans-serif;
  line-height: 1.7;
}
a { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; }
nav {
  position: sticky; top: 0; z-index: 10;
  background: rgba(11,17,32,.94);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
  padding: 16px 7%;
  display: flex; justify-content: space-between;
  align-items: center; flex-wrap: wrap; gap: 12px;
}
.logo { font-weight: 800; letter-spacing: 1px; }
nav a { color: var(--text); margin-left: 18px; font-size: 13px; }
.container { max-width: 1080px; margin: auto; padding: 0 24px; }
.hero { padding: 110px 0 85px; }
.tag { color: var(--accent); font-weight: 700; }
h1 { font-size: clamp(40px, 7vw, 68px); line-height: 1.12; margin: 15px 0; }
h2 { font-size: 30px; margin-bottom: 12px; }
.subtitle { color: var(--muted); max-width: 680px; font-size: 17px; }
.btn {
  display: inline-block; padding: 11px 20px;
  border-radius: 8px; background: var(--accent);
  color: #07111f; font-weight: 700; margin: 20px 8px 0 0;
}
.btn.secondary { background: transparent; border: 1px solid var(--border); color: var(--text); }
section { padding: 65px 0; border-top: 1px solid var(--border); }
.section-desc { color: var(--muted); margin-bottom: 28px; }
.grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 18px; }
.card {
  background: var(--panel); border: 1px solid var(--border);
  border-radius: 13px; padding: 24px;
}
.card h3 { margin-top: 0; }
.card p, li { color: var(--muted); }
.skills { display: flex; flex-wrap: wrap; gap: 10px; }
.skills span {
  background: var(--panel); border: 1px solid var(--border);
  padding: 7px 13px; border-radius: 30px; font-size: 13px;
}
footer { padding: 35px 0; color: var(--muted); text-align: center; }
@media(max-width:650px) {
  .grid { grid-template-columns: 1fr; }
  nav { padding: 14px 5%; }
  nav a { margin-left: 8px; font-size: 11px; }
  .hero { padding: 75px 0 60px; }
}
</style>
</head>
<body>

<nav>
  <div class="logo">HM. | PORTFOLIO</div>
  <div>
    <a href="#about">About</a>
    <a href="#research">Research</a>
    <a href="#publications">Publications</a>
    <a href="#certifications">Credentials</a>
  </div>
</nav>

<main class="container">

<header class="hero">
  <div class="tag">AI RESEARCHER & INDEPENDENT MODEL DEVELOPER</div>
  <h1>Hennry<br><span style="color:#60a5fa">Malelak.</span></h1>
  <p class="subtitle">
    Developing reliable, robust, and understandable AI systems.
    My research interests include Multimodal AI, Machine Learning,
    Large Language Models, RAG, and Digital Forensics.
  </p>
  <a class="btn" href="#research">Explore My Research →</a>
  <a class="btn secondary" href="https://github.com/HennryMalelak">GitHub Profile</a>
</header>

<section id="about">
  <h2>About Me</h2>
  <p class="section-desc">
    AI researcher with an interest in intelligent systems,
    machine learning, and practical AI model development.
  </p>
  <div class="grid">
    <div class="card">
      <h3>Research Interests</h3>
      <ul>
        <li>Artificial Intelligence & Machine Learning</li>
        <li>Multimodal Deepfake Detection</li>
        <li>Large Language Models</li>
        <li>Retrieval-Augmented Generation</li>
        <li>AI Security & Digital Forensics</li>
      </ul>
    </div>
    <div class="card">
      <h3>Technical Skills</h3>
      <div class="skills">
        <span>Python</span><span>Deep Learning</span>
        <span>NLP</span><span>Computer Vision</span>
        <span>Multimodal AI</span><span>LLM</span>
        <span>RAG</span><span>Cloud Computing</span>
        <span>Networking</span>
      </div>
    </div>
  </div>
</section>

<section id="research">
  <h2>Research & AI Development</h2>
  <p class="section-desc">
    Selected independent AI research and model development projects.
  </p>
  <div class="grid">
    <article class="card">
      <div class="tag">01 / RAG & DIGITAL FORENSICS</div>
      <h3>ForensicRAG</h3>
      <p>
        A forensic-oriented Retrieval-Augmented Generation
        research framework for information retrieval and analysis.
      </p>
      <a href="https://github.com/HennryMalelak/ForensicRAG">
        Explore Repository →
      </a>
    </article>
    <article class="card">
      <div class="tag">02 / LLM & GRAPH REASONING</div>
      <h3>GraphPlanner</h3>
      <p>
        An AI research project exploring LLM-guided reasoning
        and graph-based path planning.
      </p>
      <a href="https://github.com/HennryMalelak/GraphPlanner">
        Explore Repository →
      </a>
    </article>
  </div>
</section>

<section id="publications">
  <h2>Academic Publications</h2>
  <p class="section-desc">Selected published research contributions.</p>
  <div class="card">
    <h3>Designing a Monitoring System for Monitoring Damage to Learning Facilities at Dhyana Pura University</h3>
    <p>Research area: Information Systems and Monitoring Systems.</p>
    <a href="https://jurnal.undhirabali.ac.id/index.php/sintesa/article/view/496">
      Read Publication →
    </a>
  </div>
  <br>
  <div class="card">
    <h3>Implementation of Naive Bayes Classification in Predicting Student Study Length (Case Study: Dhyana Pura University)</h3>
    <p>Research area: Machine Learning and Predictive Analytics.</p>
    <a href="https://doi.org/10.31598/sintechjournal.v4i2.964">
      Read Publication →
    </a>
  </div>
</section>

<section id="certifications">
  <h2>Professional Certifications</h2>
  <p class="section-desc">
    Professional credentials and technical learning achievements.
  </p>
  <div class="grid">
    <div class="card">
      <h3>Oracle Cloud Infrastructure</h3>
      <p>Oracle Cloud Infrastructure 2025 Certified Foundations Associate</p>
      <p>Issued: August 23, 2025</p>
    </div>
    <div class="card">
      <h3>IBM Cloud</h3>
      <p>IBM Cloud Advocate Essentials</p>
      <p>Issued: June 27, 2025</p>
      <a href="https://www.credly.com/badges/361e5838-fd19-4db6-a4e8-7ffde0ffac0b">
        Verify Credential →
      </a>
    </div>
    <div class="card">
      <h3>Aruba</h3>
      <p>Certification of Proficiency</p>
      <p>Networking Technologies</p>
    </div>
    <div class="card">
      <h3>Dicoding – DTS</h3>
      <p>AI Junior Developer</p>
      <p>Artificial Intelligence Development</p>
    </div>
  </div>
</section>

<section id="contact">
  <h2>Connect With Me</h2>
  <p class="section-desc">
    Interested in AI research, collaboration, and innovative
    technology development.
  </p>
  <a class="btn" href="https://github.com/HennryMalelak">
    GitHub
  </a>
</section>

</main>

<footer>
  © 2026 Hennry Malelak · Academic & Research Portfolio
</footer>

</body>
</html>
