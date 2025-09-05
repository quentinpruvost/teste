<script lang="ts">
  import { onMount } from 'svelte';
  import { gsap } from 'gsap';
  import { ScrollTrigger } from 'gsap/dist/ScrollTrigger';
  import { Utensils, Zap, Leaf, ArrowRight, Star } from 'lucide-svelte';

  import RecipeCard from '$lib/components/recipes/RecipeCard.svelte';
  import type { Recipe } from '$lib/types/recipe';

  onMount(() => {
    gsap.registerPlugin(ScrollTrigger);

    gsap.from('.hero-content > *', { opacity: 0, y: 30, duration: 0.8, stagger: 0.2, delay: 0.2 });
    gsap.from('.hero-image', { opacity: 0, scale: 0.9, duration: 1, delay: 0.4 });

    gsap.utils.toArray<Element>('.section-title').forEach(title => {
      gsap.from(title, { scrollTrigger: { trigger: title, start: 'top 85%' }, opacity: 0, y: 40, duration: 0.8 });
    });
    gsap.utils.toArray<Element>('.recipe-card').forEach((card, i) => {
      gsap.from(card, { scrollTrigger: { trigger: card, start: 'top 85%' }, opacity: 0, y: 50, duration: 0.6, delay: i * 0.1 });
    });
    gsap.from('.why-text', { scrollTrigger: { trigger: '.why-section', start: 'top 70%' }, opacity: 0, x: -50, duration: 1 });
    gsap.from('.why-image', { scrollTrigger: { trigger: '.why-section', start: 'top 70%' }, opacity: 0, scale: 0.9, duration: 1 });
  });

  const featuredRecipes: Recipe[] = [
    { name: "Quiche au thon", image: "/images/karaage.jpg", rating: 4.7, reviews: 206 },
    { name: "Courgettes farcies", image: "/images/tonkatsu.jpg", rating: 4.7, reviews: 281 },
    { name: "Tarte tatin aux tomates", image: "/images/tempura.jpg", rating: 4.6, reviews: 150 }
  ];
</script>

<section class="relative overflow-hidden">
  <img src="/images/hero-background.jpg" alt="Arrière-plan de cuisine" class="absolute inset-0 w-full h-full object-cover z-0 opacity-20" />
  <div class="relative z-10 container mx-auto px-6 py-20 grid md:grid-cols-2 gap-12 items-center">
    <div class="hero-content text-center md:text-left">
      <h1 class="text-4xl lg:text-6xl font-bold text-text leading-tight">
        La saveur du Japon, la simplicité en plus.
      </h1>
      <p class="mt-4 text-lg text-muted max-w-lg mx-auto md:mx-0">
        Des recettes traditionnelles revisitées pour être plus saines et rapides, sans jamais sacrifier le goût authentique que vous aimez.
      </p>
      <div class="mt-8 flex flex-col sm:flex-row items-center justify-center md:justify-start gap-4">
        <a href="/recettes" class="inline-flex items-center justify-center gap-2 w-full sm:w-auto font-bold text-sm bg-primary text-white px-6 py-4 rounded-full hover:opacity-90 transition-opacity">
          Découvrir les recettes
          <ArrowRight size={16} />
        </a>
        <div class="flex items-center gap-2 text-sm text-muted">
          <div class="flex text-yellow-500"><Star size=16 class="fill-current"/></div>
          <span>**4.8/5** sur 1,200+ avis</span>
        </div>
      </div>
    </div>
    <div class="hero-image">
      <img src="/images/hero-airfryer-dish.jpg" alt="Plat japonais croustillant cuisiné à l'Air Fryer" class="rounded-2xl shadow-2xl w-full h-auto object-cover" />
    </div>
  </div>
</section>

<div class="container mx-auto px-6 py-24 space-y-24">
  <section class="text-center">
    <h2 class="section-title text-3xl md:text-4xl font-bold">Les recettes du jour</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-12">
      {#each featuredRecipes as recipe}
        <RecipeCard {recipe} />
      {/each}
    </div>
  </section>

  <section class="why-section grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
    <div class="why-image">
      <img src="/images/hero-background.jpg" alt="Air Fryer sur un plan de travail" class="rounded-2xl shadow-xl w-full h-auto object-cover"/>
    </div>
    <div class="why-text">
      <h2 class="section-title text-3xl md:text-4xl font-bold">Des saveurs authentiques, sans les inconvénients.</h2>
      <p class="mt-4 text-lg text-muted">
        L'Air Fryer sublime les plats japonais en offrant une cuisson parfaite qui préserve le goût et la texture, tout en étant bien plus saine.
      </p>
      <ul class="mt-8 space-y-6">
        <li class="flex items-start gap-4">
          <div class="bg-primary/10 p-3 rounded-full"><Utensils class="text-primary" size={24}/></div>
          <div>
            <h4 class="font-bold text-text">Moins de matières grasses</h4>
            <p class="text-muted">Obtenez un croustillant parfait avec jusqu'à 80% de matières grasses en moins.</p>
          </div>
        </li>
        <li class="flex items-start gap-4">
          <div class="bg-primary/10 p-3 rounded-full"><Zap class="text-primary" size={24}/></div>
          <div>
            <h4 class="font-bold text-text">Cuisson rapide et uniforme</h4>
            <p class="text-muted">Une technologie de circulation d'air chaud pour des plats prêts en un temps record.</p>
          </div>
        </li>
        <li class="flex items-start gap-4">
          <div class="bg-primary/10 p-3 rounded-full"><Leaf class="text-primary" size={24}/></div>
          <div>
            <h4 class="font-bold text-text">Préservation des nutriments</h4>
            <p class="text-muted">Une méthode de cuisson douce qui conserve les vitamines et minéraux essentiels.</p>
          </div>
        </li>
      </ul>
    </div>
  </section>
</div>

<style>
  .text-primary { color: var(--color-primary); }
  .text-text { color: var(--color-text); }
  .text-muted { color: var(--color-muted); }
  .bg-primary { background-color: var(--color-primary); }
  .bg-primary\/10 { background-color: rgba(245, 101, 101, 0.1); }
  .text-yellow-500 { color: #FBBF24; }
  .fill-current { fill: currentColor; }
</style>