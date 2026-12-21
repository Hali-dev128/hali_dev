<script>
	import { browser } from "$app/environment";
	import { onMount } from "svelte";

    if (browser) {
        // Spotlight Hover Effect on Cards
        document.querySelectorAll('.spotlight').forEach(card => {
          card.addEventListener('mousemove', e => {
            const rect = card.getBoundingClientRect();
            card.style.setProperty('--mouse-x', `${e.clientX - rect.left}px`);
            card.style.setProperty('--mouse-y', `${e.clientY - rect.top}px`);
          });
        });
        onMount(() => {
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
            observer.disconnect();
          }
        })
    }
</script>

<section class="container reveal">
    <div class="card spotlight" style="text-align: center; padding: 52px 24px;">
      <span class="section-label">Go back</span>
      <h2 style="margin-bottom: 12px;">Page Not Found</h2>
      <p style="color: var(--muted); max-width: 520px; margin: 0 auto 28px; font-size: 0.96rem;">
        Use the button below to go home.
      </p>
      <a
        href="/"
        class="btn btn-primary"
        style="padding: 14px 28px; font-size: 1rem;"
      >
        ← Return Home
      </a>
    </div>
</section>

<style>
    section {
        height: 85vh;
        margin-top: 40px;
    }
</style>