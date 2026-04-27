<script>
  const banks = [
    { name: 'Scotiabank',               abbr: 'SCO', color: '#E31837', image: 'https://upload.wikimedia.org/wikipedia/commons/2/22/Scotiabank_logo.svg' },
    { name: 'Santander',                abbr: 'SAN', color: '#EC0000', image: 'https://upload.wikimedia.org/wikipedia/commons/b/b8/Banco_Santander_Logotipo.svg' },
    { name: 'Banamex (Citibanamex)',    abbr: 'BAM', color: '#0066A1', image: 'https://upload.wikimedia.org/wikipedia/commons/9/92/Citibanamex_logo.svg' },
    { name: 'Banorte',                  abbr: 'BNR', color: '#E30613', image: 'https://upload.wikimedia.org/wikipedia/commons/a/ad/Banorte_logo.svg' },
    { name: 'HSBC',                     abbr: 'HSB', color: '#DB0011', image: 'https://upload.wikimedia.org/wikipedia/commons/a/aa/HSBC_logo_%282018%29.svg' },
    { name: 'Afirme',                   abbr: 'AFI', color: '#0078C8', image: 'https://upload.wikimedia.org/wikipedia/commons/5/5a/Afirme_logo.svg' },
    { name: 'Inbursa',                  abbr: 'INB', color: '#004B8D', image: 'https://upload.wikimedia.org/wikipedia/commons/9/92/Logo_de_Inbursa.svg' },
    { name: 'Banregio',                 abbr: 'BRE', color: '#0054A6', image: 'https://upload.wikimedia.org/wikipedia/commons/1/19/Logo_de_Banregio.svg' },
    { name: 'ION Financiera',           abbr: 'ION', color: '#6B21A8', image: '/images/banks/ION.png' },
    { name: 'FOVISSSTE',                abbr: 'FOV', color: '#1A5E20', image: '/images/banks/FOV.png' },
    { name: 'Cofinavit',                abbr: 'COF', color: '#1565C0', image: 'https://upload.wikimedia.org/wikipedia/commons/c/c4/Logo_INFONAVIT.svg' },
    { name: 'BX+',                      abbr: 'BX+', color: '#C9A84C', image: 'https://upload.wikimedia.org/wikipedia/commons/2/24/Logo_del_Banco_Ve_por_M%C3%A1s.svg' },
    { name: 'Banco Inmobiliario Mexicano', abbr: 'BIM', color: '#2E7D32', image: '/images/banks/BIM.png' },
    { name: 'Infonavit',                abbr: 'INF', color: '#B71C1C', image: 'https://upload.wikimedia.org/wikipedia/commons/c/c4/Logo_INFONAVIT.svg' },
  ];
</script>

<section
  id="aliados"
  class="py-20 relative"
  style="background: rgba(8,15,26,0.6);"
>
  <div class="max-w-6xl mx-auto px-4 md:px-8">

    <!-- Header -->
    <div class="text-center mb-14">
      <span class="section-badge mb-6">Aliados Financieros</span>
      <h2 class="font-heading text-3xl md:text-5xl font-bold text-white mt-4 mb-4">
        Trabajamos con los <span class="gradient-text">mejores bancos</span>
      </h2>
      <p class="max-w-2xl mx-auto text-base" style="color: var(--text-muted);">
        Tenemos convenio con las principales instituciones financieras de México
        para ofrecerte la mejor tasa y las condiciones más favorables.
      </p>
    </div>

    <!-- Bank Grid -->
    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-7 gap-4">
      {#each banks as bank}
        <div
          class="flex flex-col items-center justify-center gap-2 p-4 rounded-xl transition-all duration-300 cursor-default group"
          style="background: rgba(255,255,255,0.03); border: 1px solid rgba(255,255,255,0.06);"
          onmouseenter={e => {
            e.currentTarget.style.borderColor = 'rgba(0,174,239,0.35)';
            e.currentTarget.style.background = 'rgba(201,168,76,0.05)';
            e.currentTarget.style.transform = 'translateY(-4px)';
          }}
          onmouseleave={e => {
            e.currentTarget.style.borderColor = 'rgba(255,255,255,0.06)';
            e.currentTarget.style.background = 'rgba(255,255,255,0.03)';
            e.currentTarget.style.transform = 'translateY(0)';
          }}
        >
          <!-- Badge circle -->
          {#if bank.image}
            <div class="w-10 h-10 rounded-full bg-white flex items-center justify-center p-1.5 overflow-hidden" style="box-shadow: 0 2px 8px rgba(0,0,0,0.3);">
              <img src={bank.image} alt="{bank.name} logo" class="w-full h-full object-contain" style="mix-blend-mode: multiply;" />
            </div>
          {:else}
            <div
              class="w-10 h-10 rounded-full flex items-center justify-center text-white font-bold text-xs"
              style="background: {bank.color}; opacity: 0.9;"
            >
              {bank.abbr}
            </div>
          {/if}
          <span class="text-center text-[10px] leading-tight" style="color: var(--text-muted);">
            {bank.name}
          </span>
        </div>
      {/each}
    </div>

    <!-- Trust note -->
    <p class="text-center text-xs mt-10" style="color: rgba(143,163,184,0.4);">
      * Las instituciones mencionadas son aliadas comerciales independientes. La Fontaine actúa como gestor certificado.
    </p>
  </div>
</section>
