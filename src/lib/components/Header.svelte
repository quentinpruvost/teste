<script>
  import { onMount } from 'svelte';
  let hasScrolled = false;

  onMount(() => {
    const handleScroll = () => {
      hasScrolled = window.scrollY > 20;
    };
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  });
</script>

<header 
  class="fixed top-0 left-0 w-full z-50 transition-all duration-300"
  class:shadow-md={hasScrolled}
  class:bg-background={hasScrolled}
  class:bg-transparent={!hasScrolled}
>
  <div class="container mx-auto px-6 py-4 flex justify-between items-center">
    <a href="/" class="text-2xl font-bold tracking-wider hover:opacity-80 transition-opacity">
      AirFryer<span class="text-primary">Japon</span>
    </a>
    <nav>
      <ul class="flex space-x-8">
        <li>
          <a href="/" class="text-text font-medium relative after:absolute after:bottom-0 after:left-0 after:w-0 after:h-0.5 after:bg-primary after:transition-all after:duration-300 hover:after:w-full">Accueil</a>
        </li>
        <li>
          <a href="/recettes" class="text-text font-medium relative after:absolute after:bottom-0 after:left-0 after:w-0 after:h-0.5 after:bg-primary after:transition-all after:duration-300 hover:after:w-full">Recettes</a>
        </li>
        <li>
          <a href="/a-propos" class="text-text font-medium relative after:absolute after:bottom-0 after:left-0 after:w-0 after:h-0.5 after:bg-primary after:transition-all after:duration-300 hover:after:w-full">À Propos</a>
        </li>
      </ul>
    </nav>
  </div>
</header>

<style>
  /* On utilise nos variables CSS pour les couleurs */
  .bg-background {
    background-color: var(--color-background);
  }
  .text-primary {
    color: var(--color-primary);
  }
  .text-text {
    color: var(--color-text);
  }
  .after\:bg-primary::after {
    background-color: var(--color-primary);
  }
</style>