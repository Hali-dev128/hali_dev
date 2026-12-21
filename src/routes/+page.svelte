<script>
	import { browser } from "$app/environment";
	import { onMount } from "svelte";
  import Bingham_clinic from '$lib/assets/Bingham_clinic.png'
  import Bingmart from '$lib/assets/Bingmart.png'
  import Expense_tracker from '$lib/assets/Expense_tracker.png'
  import Hali_laundry from '$lib/assets/Hali_laundry.png'
  import Snack_to_the_past from '$lib/assets/Snack_to_the_past.png'

  if (browser) {
    // Mobile Menu
    const toggle = document.getElementById('mobile-toggle');
    const navMenu = document.getElementById('nav-menu');
    toggle.addEventListener('click', () => navMenu.classList.toggle('open'));
    navMenu.querySelectorAll('a').forEach(a => a.addEventListener('click', () => navMenu.classList.remove('open')));

    // Project Tabs
    const tabBtns = document.querySelectorAll('.tab-btn');
    const panels = {
      featured: document.getElementById('panel-featured'),
      archive: document.getElementById('panel-archive')
    };
    tabBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        tabBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        Object.values(panels).forEach(p => p.classList.remove('active'));
        panels[btn.dataset.tab].classList.add('active');
      });
    });

    // Spotlight Hover Effect on Cards
    document.querySelectorAll('.spotlight').forEach(card => {
      card.addEventListener('mousemove', e => {
        const rect = card.getBoundingClientRect();
        card.style.setProperty('--mouse-x', `${e.clientX - rect.left}px`);
        card.style.setProperty('--mouse-y', `${e.clientY - rect.top}px`);
      });
    });

    // FAQ Accordion
    document.querySelectorAll('.faq-item').forEach(item => {
      item.querySelector('.faq-q').addEventListener('click', () => {
        const isOpen = item.classList.contains('open');
        document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
        if (!isOpen) item.classList.add('open');
      });
    });
    
    onMount(() => {
      window.addEventListener('scroll', () => {
        const h = document.documentElement;
        const pct = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100;
        document.getElementById('scroll_progress').style.width = `${pct}%`;
      });
      // Reveal on Scroll
      const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add('visible');
            observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.12 });
      document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

      return () => {
        window.removeEventListener('scroll');
        observer.disconnect();
      }
    })
  }
</script>

<main class="grid gap-10 pb-10">
  <!-- Hero -->
  <section class="hero container">
    <div class="badge"><span class="pulse-dot"></span> Available for freelance projects • Abuja, NG</div>
    <h1>Clean, fast websites built to convert.</h1>
    <p>
      I'm <strong>Odumu Muhammad Halidu</strong>, the developer behind Hali.dev. I build responsive,
      offline-capable web apps and business websites using HTML, CSS, JavaScript, and SvelteKit.
    </p>
    <div class="hero-actions">
      <a href="#work" class="btn btn-primary">View Selected Work →</a>
      <a href="#contact" class="btn btn-ghost">Let's talk</a>
    </div>

    <div class="proof-bar reveal">
      <div class="proof-item"><strong>SvelteKit & JS</strong>Modern frontend stack</div>
      <div class="proof-item"><strong>Offline-First UX</strong>Built for real-world networks</div>
      <div class="proof-item"><strong>BSc CS '27</strong>Bingham University</div>
      <div class="proof-item"><strong>3–5 Days</strong>Typical landing page turnaround</div>
    </div>
  </section>

  <!-- Work / Case Studies -->
  <section id="work" class="container reveal">
    <div class="section-head">
      <div>
        <span class="section-label">Selected Work</span>
        <h2>Projects that solve real workflows.</h2>
      </div>
      <div class="tabs" role="tablist">
        <button class="tab-btn active" data-tab="featured" role="tab">Featured Work (2)</button>
        <button class="tab-btn" data-tab="archive" role="tab">Earlier Builds (3)</button>
      </div>
    </div>

    <!-- Featured -->
    <div id="panel-featured" class="projects-panel active grid-2">
      <article class="card spotlight">
        <div class="preview-frame">
          <img
            src={Hali_laundry} 
            alt="Hali laundry screenshot" 
            decoding="async"
            loading="eager"
          />
        </div>
        <h3>Hali Laundry</h3>
        <div class="case-spec">
          <span><b>Problem:</b> Local laundry operations needed a fast, resilient order UI that works smoothly on flaky internet.</span>
          <span><b>Built:</b> Offline-capable glassmorphic management web app with a demo login mode.</span>
          <span><b>Stack focus:</b> Clean state transitions and responsive mobile layouts.</span>
        </div>
        <div class="pills">
          <span class="pill">SvelteKit</span>
          <span class="pill">Tailwind CSS</span>
          <span class="pill">Offline-First</span>
        </div>
        <a href="https://hali-laundry-b4zc.vercel.app" target="_blank" rel="noopener noreferrer" class="card-link">Open live demo ↗</a>
      </article>

      <article class="card spotlight">
        <div class="preview-frame">
          <img src={Bingham_clinic} alt="Bingham eClinic screenshot"
            decoding="async"
            loading="eager"
          />
        </div>
        <h3>Bingham eClinic</h3>
        <div class="case-spec">
          <span><b>Problem:</b> Paper-heavy clinic intake slows down file retrieval between triage and consultation.</span>
          <span><b>Built:</b> Final-year system centered on fast patient file retrieval, nurse triage vitals, and a doctor's workbench.</span>
          <span><b>Scope:</b> Streamlined end-to-end clinical workflow.</span>
        </div>
        <div class="pills">
          <span class="pill">SvelteKit 5</span>
          <span class="pill">Node.js</span>
          <span class="pill">MongoDB</span>
        </div>
      </article>
    </div>

    <!-- Archive -->
     <div id="panel-archive" class="projects-panel grid-3">
      <article class="card spotlight">
        <div class="preview-frame">
          <img src={Expense_tracker} alt="Expense tracker screenshot"
            decoding="async"
            loading="eager"
          />
        </div>
        <h3>Expense tracker</h3>
        <div class="case-spec">
          <span>Personal expense tracker allowing users to log and categorize expenses with monthly spending summaries.</span>
          <span><b>Key features:</b> Dynamic inputs, localStorage persistence, responsive UI.</span>
        </div>
        <div class="pills">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">SvelteKit</span>
        </div>
      </article>

      <article class="card spotlight">
        <div class="preview-frame">
          <img src={Snack_to_the_past} alt="Snack to the Past screenshot"
            decoding="async"
            loading="eager"
          />
        </div>
        <h3>Snack to the Past</h3>
        <div class="case-spec">
          <span>Food history blog exploring how traditional snacks evolved into modern favorites.</span>
          <span><b>Key features:</b> Article layout, instant search filter, mobile-first design.</span>
        </div>
        <div class="pills">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">SvelteKit</span>
        </div>
      </article>

      <article class="card spotlight">
        <div class="preview-frame">
          <img src={Bingmart} alt="BingMart screenshot"
            decoding="async"
            loading="eager"
          />
        </div>
        <h3>BingMart</h3>
        <div class="case-spec">
          <span>Promotional landing site for an online student store highlighting featured products and student entrepreneurs.</span>
          <span><b>Key features:</b> Product cards, responsive grid, clear call-to-action sections.</span>
        </div>
        <div class="pills">
          <span class="pill">HTML</span>
          <span class="pill">CSS</span>
          <span class="pill">Responsive Grid</span>
        </div>
      </article>
    </div>
  </section>

  <!-- Services -->
  <section id="services" class="container reveal">
    <div class="section-head">
      <div>
        <span class="section-label">Services</span>
        <h2>Focused on speed, polish, and reliability.</h2>
      </div>
    </div>
    <div class="grid-2">
      <div class="card spotlight">
        <h3>Offline-First Web Apps</h3>
        <p style="color: var(--muted); font-size: 0.94rem;">
          Applications engineered to handle slow or unstable internet gracefully, keeping local business workflows responsive and reliable.
        </p>
      </div>
      <div class="card spotlight">
        <h3>Responsive UI & Design</h3>
        <p style="color: var(--muted); font-size: 0.94rem;">
          Mobile-first layouts with clean visual hierarchy, subtle motion, and smooth performance across phones, tablets, and desktops.
        </p>
      </div>
      <div class="card spotlight">
        <h3>Performance & SEO Basics</h3>
        <p style="color: var(--muted); font-size: 0.94rem;">
          Semantic HTML5, proper meta tags, descriptive alt text, clean URLs, and lightweight assets so your site loads fast and ranks cleanly.
        </p>
      </div>
      <div class="card spotlight">
        <h3>Reliable Delivery & Handoff</h3>
        <p style="color: var(--muted); font-size: 0.94rem;">
          Maintainable SvelteKit and JavaScript code, staging previews during the build, bug fixes, and ongoing maintenance when you need updates.
        </p>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="container reveal">
    <div class="card spotlight" style="padding: 36px;">
      <span class="section-label">About Me</span>
      <h2 style="margin-bottom: 14px;">Hey, I'm Odumu Muhammad Halidu.</h2>
      <p style="color: var(--muted); max-width: 760px; margin-bottom: 22px;">
        I'm a final-year Computer Science student at Bingham University ('27) and a SIWES software development alumnus from HIIT PLC.
        Through <strong>Hali.dev</strong>, I help businesses, startups, and student entrepreneurs turn ideas into fast, clean, maintainable websites—even if they're starting from scratch.
      </p>
      <div class="pills">
        <span class="pill">HTML5</span>
        <span class="pill">CSS3</span>
        <span class="pill">JavaScript (ES6+)</span>
        <span class="pill">SvelteKit</span>
        <span class="pill">Tailwind CSS</span>
        <span class="pill">Node.js</span>
        <span class="pill">MongoDB</span>
      </div>
    </div>
  </section>

  <!-- FAQs -->
  <section id="faqs" class="container reveal">
    <div class="section-head">
      <div>
        <span class="section-label">FAQs</span>
        <h2>Common questions, straight answers.</h2>
      </div>
    </div>
    <div class="faq-list">
      <div class="faq-item">
        <button class="faq-q">What kind of websites do you build? <span class="faq-icon">+</span></button>
        <div class="faq-a">I specialize in clean, responsive, lightweight websites and web apps for small businesses, startups, and student entrepreneurs—from landing pages to operational tools.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">Will my website work on phones and tablets? <span class="faq-icon">+</span></button>
        <div class="faq-a">Yes. Every build is mobile-first and responsive, automatically adapting across phones, tablets, and desktop screens.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">Do you provide SEO services? <span class="faq-icon">+</span></button>
        <div class="faq-a">I implement technical SEO fundamentals—proper meta tags, semantic HTML, fast loading, and clean structure—so Google can index your site cleanly.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">How long will it take to finish my website? <span class="faq-icon">+</span></button>
        <div class="faq-a">A focused landing page typically takes 3–5 days. A full small-business website or custom web app usually takes 1–2 weeks. You'll get a clear timeline upfront.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q">How much do you charge? <span class="faq-icon">+</span></button>
        <div class="faq-a">Pricing depends on what you need, with flexible rates for students, startups, and small businesses. Just send me a message on WhatsApp and we can figure out what fits your budget.</div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="container reveal">
    <div class="card spotlight" style="text-align: center; padding: 52px 24px;">
      <span class="section-label">Get in Touch</span>
      <h2 style="margin-bottom: 12px;">Ready to launch your next website?</h2>
      <p style="color: var(--muted); max-width: 520px; margin: 0 auto 28px; font-size: 0.96rem;">
        Send me a quick message on WhatsApp with what you're building. No long forms—just a direct conversation.
      </p>
      <a
        href="https://wa.me/2349156592541?text=Hi%20Hali.dev!%20I'd%20like%20to%20discuss%20a%20website%20project."
        target="_blank"
        rel="noopener noreferrer"
        class="btn btn-primary"
        style="padding: 14px 28px; font-size: 1rem;"
      >
        Message me on WhatsApp ↗
      </a>
    </div>
  </section> 
</main>

<footer>
  <div class="container footer-inner">
    <p>© 2026 Hali.dev — Built by Odumu Muhammad Halidu.</p>
    <div class="footer-links">
      <a href="#work">Work</a>
      <a href="#services">Services</a>
      <a href="#faqs">FAQs</a>
      <a href="#contact">Contact</a>
    </div>
  </div>
</footer>

<style>
	.preview-frame {
		min-height: 120px;
		max-height: 260px;
    	margin-bottom: 20px;
		border-radius: 12px;
		overflow: hidden;
		background: linear-gradient(135deg, rgba(99, 102, 241, 0.24), #111827);
		border: 1px solid rgba(255, 255, 255, 0.12);
	}

	.preview-frame img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}
</style>
