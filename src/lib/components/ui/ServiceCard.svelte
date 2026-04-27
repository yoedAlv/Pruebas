<script>
  let {
    icon = '',
    title = '',
    description = '',
    tags = [],
    href = ''
  } = $props();
</script>

<div
  class="service-card group flex flex-col h-full"
  style="border-radius: 1rem;"
>
  <!-- Icon -->
  <div
    class="w-14 h-14 rounded-xl flex items-center justify-center mb-6 transition-all duration-400 shrink-0"
    style="background: rgba(0,174,239,0.1); border: 1px solid rgba(0,174,239,0.18);"
  >
    <svg
      class="w-7 h-7 transition-colors duration-400"
      style="color: var(--cyan);"
      fill="none"
      stroke="currentColor"
      viewBox="0 0 24 24"
    >
      {@html icon}
    </svg>
  </div>

  <!-- Content -->
  <h3 class="font-heading font-bold text-white text-xl mb-3 leading-snug group-hover:text-cyan-400 transition-colors duration-300">
    {title}
  </h3>
  <p class="text-sm leading-relaxed flex-1 mb-5" style="color: var(--text-muted);">
    {description}
  </p>

  <!-- Tags -->
  {#if tags.length > 0}
    <div class="flex flex-wrap gap-2 mb-5">
      {#each tags as tag}
        <span
          class="text-xs px-3 py-1 rounded-full"
          style="background: rgba(0,174,239,0.08); color: var(--cyan); border: 1px solid rgba(0,174,239,0.18);"
        >
          {tag}
        </span>
      {/each}
    </div>
  {/if}

  <!-- CTA link -->
  {#if href}
    <a
      {href}
      class="inline-flex items-center gap-2 text-sm font-semibold transition-all duration-300 mt-auto"
      style="color: var(--cyan);"
    >
      Conocer más
      <svg class="w-4 h-4 transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"/>
      </svg>
    </a>
  {/if}
</div>
