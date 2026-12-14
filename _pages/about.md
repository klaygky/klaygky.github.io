---
layout: homepage
permalink: /
title: "Keyu Guo"
excerpt: "Keyu Guo is a Ph.D. student at Chang’an University working on visual grounding, multimodal learning, and computer vision. Keyu was a visiting Ph.D. student at Politecnico di Milano from November 2025 to November 2026."
redirect_from:
  - /about/
  - /about.html
---

<div class="shell">
  <div id="profile" class="legacy-anchor" aria-hidden="true"></div>
  <section class="hero" id="about-me" aria-labelledby="hero-title">
    <div class="hero-identity">
      <h1 id="hero-title">{{ site.author.name | escape }} <span lang="zh-Hans">郭柯宇</span></h1>
      <p class="hero-field">Computer Vision &amp; Multimodal Learning</p>
    </div>
    <figure class="profile-figure">
      <img src="{{ site.author.avatar | relative_url }}" alt="Portrait of {{ site.author.name | escape }}" width="768" height="1098" fetchpriority="high">
      <figcaption><span>Xi’an, China</span><span class="location-divider" aria-hidden="true">·</span><span>Milan, Italy</span></figcaption>
    </figure>
    <div class="hero-bio">
      <div class="bio">
        <p>Hi<span lang="zh-Hans">，大家好，我是郭柯宇。</span></p>
        <p>I am a Ph.D. student in <strong>Traffic Information Engineering and Control</strong> at <a href="https://www.chd.edu.cn/">Chang’an University</a> and a member of the <a href="http://vlp.chd.edu.cn/">Visual Language Perception (VLP) Team</a>. I am supervised by <a href="https://js.chd.edu.cn/xxgcxy/shs/main.psp">Prof. Huansheng Song (<span lang="zh-Hans">宋焕生</span>)</a> and co-supervised by <a href="https://js.chd.edu.cn/sjkxyrgzn/ssj102">Prof. Shijie Sun (<span lang="zh-Hans">孙士杰</span>)</a>.</p>
        <p>From November 2025 to November 2026, I was a visiting Ph.D. student at <a href="https://www.polimi.it/en/">Politecnico di Milano</a>. During the visit, I worked with <a href="https://boracchi.faculty.polimi.it/">Prof. Giacomo Boracchi</a> and received support from the <strong>China Scholarship Council (CSC)</strong>.</p>
      </div>
      <p class="research-interests">My <strong>research interests</strong> include visual grounding, multimodal learning, multi-object tracking, and medical anomaly detection.</p>
      <ul class="profile-links" role="list" aria-label="Email and research profiles">
        <li><a href="mailto:{{ site.author.email | escape }}">Email</a></li>
        <li><a href="{{ site.author.googlescholar | escape }}">Google Scholar</a></li>
        <li><a href="{{ site.author.orcid | escape }}">ORCID</a></li>
        <li><a href="{{ site.author.researchgate | escape }}">ResearchGate</a></li>
      </ul>
    </div>
  </section>

  <div id="-news" class="legacy-anchor" aria-hidden="true"></div>
  <section class="section split-section" id="news" aria-labelledby="news-title">
    <h2 id="news-title">News</h2>
    <ul class="news-list" role="list">
      {% for item in site.data.home_news %}
        {% include home-news-item.html item=item %}
      {% endfor %}
    </ul>
  </section>

  <div id="-selected-publications" class="legacy-anchor" aria-hidden="true"></div>
  <section class="section publications" id="publications" aria-labelledby="publications-title">
    <div class="section-heading">
      <h2 id="publications-title">Selected publications</h2>
      <a class="line-link" href="{{ site.author.googlescholar | escape }}">Full list on Google Scholar <span class="arrow" aria-hidden="true">↗</span></a>
    </div>
    <ul class="paper-list" role="list">
      {% for paper in site.data.home_publications %}
        <li>
          <article class="paper">
            <div class="paper-figure">
              <img src="{{ paper.image | relative_url }}" alt="" loading="lazy" decoding="async">
            </div>
            <div class="paper-copy">
              <p class="venue-line paper-venue">
                <span>{{ paper.venue | escape }}</span>
                {% include venue-rank.html venue=paper.venue %}
              </p>
              <h3>
                <a href="{{ paper.url | escape }}">
                  {{ paper.title | escape }} <span class="arrow paper-arrow" aria-hidden="true">↗</span>
                </a>
              </h3>
              <p class="paper-authors"><strong>{{ site.author.name | escape }}</strong>, {{ paper.coauthors | escape }}</p>
            </div>
          </article>
        </li>
      {% endfor %}
    </ul>
  </section>

  <div class="section credentials">
    <div>
      <div id="-educations" class="legacy-anchor" aria-hidden="true"></div>
      <section id="education" aria-labelledby="education-title">
        <h2 id="education-title">Education</h2>
        <ol class="timeline timeline--education" role="list">
          <li>
            <img class="education-logo" src="{{ '/images/education/politecnico-di-milano.webp' | relative_url }}" alt="" width="393" height="129" loading="lazy" decoding="async">
            <div>
              <span class="entry-date">Nov 2025 – Nov 2026</span>
              <strong>Visiting Ph.D. Student</strong>
              <span>Politecnico di Milano · Milan, Italy</span>
            </div>
          </li>
          <li>
            <img class="education-logo education-logo--seal" src="{{ '/images/education/changan-university.webp' | relative_url }}" alt="" width="192" height="192" loading="lazy" decoding="async">
            <div>
              <span class="entry-date">Sep 2022 – Present</span>
              <strong>Ph.D. Student</strong>
              <span>Chang’an University · Xi’an, China</span>
            </div>
          </li>
          <li>
            <img class="education-logo education-logo--seal" src="{{ '/images/education/changan-university.webp' | relative_url }}" alt="" width="192" height="192" loading="lazy" decoding="async">
            <div>
              <span class="entry-date">Sep 2018 – Jun 2022</span>
              <strong>Bachelor’s Degree</strong>
              <span>Chang’an University · Xi’an, China</span>
            </div>
          </li>
        </ol>
      </section>
    </div>
    <div>
      <div id="-honors-and-awards" class="legacy-anchor" aria-hidden="true"></div>
      <section id="awards" aria-labelledby="awards-title">
        <h2 id="awards-title">Honors &amp; awards</h2>
        <ol class="timeline timeline--awards" role="list">
          <li>
            <time class="entry-date" datetime="2026-10">Oct 2026</time>
            <div><strong>National Scholarship</strong></div>
          </li>
          <li>
            <time class="entry-date" datetime="2025-05">May 2025</time>
            <div><strong>China Scholarship Council (CSC) Scholarship</strong><span>China-Built High-Level University Consortium Program</span></div>
          </li>
          <li>
            <time class="entry-date" datetime="2024-12">Dec 2024</time>
            <div><strong>National Third Prize</strong><span>China Graduate Contest on Smart-city Technology and Creative Design</span></div>
          </li>
        </ol>
      </section>
    </div>
  </div>

  <div id="-services" class="legacy-anchor" aria-hidden="true"></div>
  <section class="section service" id="academic-service" aria-labelledby="service-title">
    <h2 id="service-title">Academic service</h2>
    <div class="service-grid">
      <section class="reviewer-group" aria-labelledby="journal-reviewer">
        <h3 id="journal-reviewer">Journal reviewer</h3>
        <ul class="service-list" role="list">
          <li>IEEE Transactions on Circuits and Systems for Video Technology</li>
          <li>Knowledge-Based Systems</li>
          <li>Pattern Recognition</li>
          <li>Pattern Recognition Letters</li>
          <li>Neurocomputing</li>
          <li>Information Fusion</li>
          <li>Expert Systems with Applications</li>
          <li>Image and Vision Computing</li>
          <li>Computers &amp; Electrical Engineering</li>
          <li>Biomedical Signal Processing and Control</li>
          <li>Information Processing in Agriculture</li>
          <li>Journal of the Franklin Institute</li>
        </ul>
      </section>
      <div class="conference-column">
        <section class="reviewer-group" aria-labelledby="conference-reviewer">
          <h3 id="conference-reviewer">Conference reviewer</h3>
          <ul class="service-list" role="list">
            <li>AAAI Conference on Artificial Intelligence <strong>(AAAI)</strong></li>
            <li>IEEE/CVF Conference on Computer Vision and Pattern Recognition <strong>(CVPR)</strong></li>
            <li>IEEE/CVF International Conference on Computer Vision <strong>(ICCV)</strong></li>
            <li>IEEE International Conference on Multimedia and Expo <strong>(ICME)</strong></li>
            <li>International Joint Conference on Neural Networks <strong>(IJCNN)</strong></li>
            <li>Chinese Conference on Pattern Recognition and Computer Vision <strong>(PRCV)</strong></li>
            <li>ACM International Conference on Multimedia <strong>(ACM MM)</strong></li>
          </ul>
        </section>
        <section class="chair-role" aria-labelledby="chair-title">
          <h3 id="chair-title">Session chair</h3>
          <p>IEEE World Congress on Computational Intelligence <strong>(WCCI 2026)</strong></p>
        </section>
      </div>
    </div>
  </section>

  <div id="-invited-talks" class="legacy-anchor" aria-hidden="true"></div>
  <section class="section split-section" id="talks" aria-labelledby="talks-title">
    <h2 id="talks-title">Invited talks</h2>
    <article class="talk">
      <p class="entry-date"><time datetime="2026-06-03">3 Jun 2026</time> <span aria-hidden="true">/</span> University of Twente</p>
      <h3>Towards Object-Centric and 3D-Aware Scene Understanding from Monocular Images</h3>
      <p>Invited by Prof. Nicola Strisciuglio</p>
    </article>
  </section>
</div>

<div id="-mail" class="legacy-anchor" aria-hidden="true"></div>
<section class="contact" id="contact" aria-labelledby="contact-title">
  <div class="shell split-section">
    <div>
      <h2 id="contact-title">Contact</h2>
      <p>If you share similar research interests or would like to collaborate, feel free to get in touch.</p>
    </div>
    <a class="contact-email" href="mailto:{{ site.author.email | escape }}">{{ site.author.email | escape }} <span class="arrow" aria-hidden="true">↗</span></a>
  </div>
</section>
