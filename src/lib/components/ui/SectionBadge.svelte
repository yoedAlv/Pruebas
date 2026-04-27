<script>
  let { label = '', centered = false } = $props();
</script>

<span class="
  inline-block px-4 py-1.5 rounded-full bg-white shadow-sm border border-stone-200/50
  text-brand font-black uppercase text-[10px] tracking-[0.3em]
  {centered ? 'mx-auto block w-fit' : ''}
">
  {label}
</span>
