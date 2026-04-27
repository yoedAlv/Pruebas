<script>
  import './layout.css';
  import Navbar from '$lib/components/layout/Navbar.svelte';
  import Footer from '$lib/components/layout/Footer.svelte';
  import BackgroundCarousel from '$lib/components/layout/BackgroundCarousel.svelte';
  import WhatsAppButton from '$lib/components/ui/WhatsAppButton.svelte';

  let { children } = $props();
</script>

<svelte:head>
  <title>Servicios jurídicos integrales — La Fontaine Corporativo</title>
  <meta name="description" content="Asesoría y consultoría en las ramas jurídicas: civil, penal, administrativa, notarial, registral, contable y fiscal. Especialistas en gestión de créditos y fianzas." />
  <meta name="keywords" content="servicios jurídicos integrales, asesoría jurídica, derecho civil, derecho penal, derecho administrativo, derecho notarial, derecho registral, contable, fiscal, gestión de créditos, La Fontaine Corporativo" />
  <meta name="robots" content="index, follow" />

  <!-- Open Graph -->
  <meta property="og:title" content="Servicios jurídicos integrales — La Fontaine Corporativo" />
  <meta property="og:description" content="Asesoría y consultoría en las ramas jurídicas: civil, penal, administrativa, notarial, registral, contable y fiscal. Especialistas en gestión de créditos." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://www.lafontainecorporativo.com" />
  <meta property="og:image" content="/images/Logo-png.png" />

  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Servicios jurídicos integrales — La Fontaine" />
  <meta name="twitter:description" content="Asesoría y consultoría jurídica: civil, penal, administrativa, notarial, registral, contable y fiscal." />

  <!-- Schema.org -->
  {@html `<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "LegalService",
    "name": "La Fontaine Corporativo",
    "description": "Asesoría y consultoría en las ramas jurídicas: civil, penal, administrativa, notarial, registral, contable y fiscal.",
    "url": "https://www.lafontainecorporativo.com",
    "logo": "https://www.lafontainecorporativo.com/images/Logo-png.png",
    "telephone": "+52-729-162-0069",
    "email": "contacto@lafontainecorporativo.com",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Av. Marie Curie 621, Residencial Los Científicos",
      "addressLocality": "Toluca de Lerdo",
      "addressRegion": "Estado de México",
      "postalCode": "50075",
      "addressCountry": "MX"
    },
    "areaServed": "Estado de México",
    "serviceType": ["Derecho Civil", "Derecho Penal", "Derecho Administrativo", "Derecho Notarial", "Derecho Registral", "Contable y Fiscal", "Gestión de Créditos", "Fianzas"]
  }
  <\/script>`}
</svelte:head>

<BackgroundCarousel />

<Navbar />

<main>
  {@render children()}
</main>

<Footer />

<WhatsAppButton />
