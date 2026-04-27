<script>
  const images = [
    '/images/hero-bg.png',
    '/images/creditos-bg.png',
  ];

  let currentIndex = $state(0);

  $effect(() => {
    const interval = setInterval(() => {
      currentIndex = (currentIndex + 1) % images.length;
    }, 8000);
    return () => clearInterval(interval);
  });
</script>

<div class="fixed inset-0 -z-10 overflow-hidden pointer-events-none" style="background: var(--primary);">

  {#each images as image, i}
    <div
      class="absolute inset-0 transition-opacity duration-[3000ms] ease-in-out animate-slow-zoom"
      style="
        background-image: url('{image}');
        background-size: cover;
        background-position: center;
        opacity: {currentIndex === i ? '0.18' : '0'};
      "
    ></div>
  {/each}

  <!-- Deep gradient overlay for dark base -->
  <div
    class="absolute inset-0"
    style="background: linear-gradient(135deg, rgba(15,28,46,0.92) 0%, rgba(8,15,26,0.85) 100%);"
  ></div>

  <!-- Subtle dot pattern -->
  <div
    class="absolute inset-0 opacity-[0.04]"
    style="background-image: radial-gradient(circle, #c9a84c 1px, transparent 0); background-size: 40px 40px;"
  ></div>
</div>

<style>
  div { will-change: opacity; }
</style>
