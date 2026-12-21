<script>
	import { browser } from "$app/environment";
	import { onMount } from "svelte";

    if (browser) {
        onMount(() => {
          window.addEventListener('scroll', () => {
                const h = document.documentElement;
                const pct = (h.scrollTop / (h.scrollHeight - h.clientHeight)) * 100;
                document.getElementById('scroll_progress').style.width = `${pct}%`;
          });
    
          return () => {
            window.removeEventListener('scroll');

          }
        })
    }
</script>

<div id="scroll_progress"></div>

<header>
  <div class="container nav-inner">
    <a href="/" class="logo">Hali<span>.dev</span></a>
    <nav id="nav-menu">
      <a href="#work">Work</a>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#faqs">FAQs</a>
      <a href="#contact" class="btn btn-primary">Let's work together</a>
    </nav>
    <button class="mobile-toggle" id="mobile-toggle" aria-label="Toggle Menu">☰</button>
  </div>
</header>