<script>
  let { value = 0, suffix = '', prefix = '', label = '', description = '' } = $props();

  let displayed = $state(0);
  let ref;
  let started = $state(false);

  $effect(() => {
    if (!ref) return;
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && !started) {
          started = true;
          const duration = 1800;
          const steps = 60;
          const increment = value / steps;
          let current = 0;
          const timer = setInterval(() => {
            current += increment;
            if (current >= value) {
              displayed = value;
              clearInterval(timer);
            } else {
              displayed = Math.floor(current);
            }
          }, duration / steps);
        }
      },
      { threshold: 0.3 }
    );
    observer.observe(ref);
    return () => observer.disconnect();
  });
</script>

<div bind:this={ref} class="text-center group">
  <div
    class="text-5xl md:text-6xl font-heading font-black mb-2"
    style="background: linear-gradient(135deg, var(--cyan) 0%, var(--blue) 100%);
           -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;"
  >
    {prefix}{displayed}{suffix}
  </div>
  <div class="text-white font-heading font-bold text-sm uppercase tracking-wider mb-1">{label}</div>
  {#if description}
    <div class="text-xs leading-relaxed" style="color: var(--text-muted);">{description}</div>
  {/if}
</div>
