<script lang="ts">
  import { Search, Salad, Utensils, Cake, Soup } from 'lucide-svelte';
  import RecipeCard from '$lib/components/recipes/RecipeCard.svelte';
  import type { Recipe } from '$lib/types/recipe';

  // Données de démonstration pour les catégories
  const categories = [
    { name: 'Entrées', icon: Salad },
    { name: 'Plats', icon: Utensils },
    { name: 'Desserts', icon: Cake },
    { name: 'Soupes', icon: Soup },
  ];

  // Données de démonstration pour les recettes populaires
  const popularRecipes: Recipe[] = [
    { name: "Tarte tatin aux tomates", image: "/images/tempura.jpg", rating: 4.6, reviews: 150 },
    { name: "Courgettes farcies", image: "/images/tonkatsu.jpg", rating: 4.7, reviews: 281 },
    { name: "Quiche au thon", image: "/images/karaage.jpg", rating: 4.7, reviews: 206 },
    { name: "Poulet Katsu croustillant", image: "/images/hero-airfryer-dish.jpg", rating: 4.9, reviews: 350 },
    { name: "Gyoza grillés", image: "/images/tonkatsu.jpg", rating: 4.8, reviews: 290 },
    { name: "Tempura de légumes", image: "/images/tempura.jpg", rating: 4.5, reviews: 180 },
  ];
</script>

<div class="container mx-auto px-6 py-12">

  <section class="text-center py-16">
    <h1 class="text-4xl md:text-5xl font-bold text-text">Trouvez la recette parfaite</h1>
    <p class="mt-4 text-lg text-muted max-w-2xl mx-auto">
      Recherchez parmi des centaines de recettes testées et approuvées pour votre Air Fryer.
    </p>
    <div class="relative mt-8 max-w-xl mx-auto">
      <Search class="absolute left-5 top-1/2 -translate-y-1/2 text-muted" size={22} />
      <input
        type="text"
        placeholder="Un ingrédient, un plat (ex: poulet, tempura...)"
        class="w-full border border-border bg-white rounded-full py-4 pl-14 pr-6 text-lg focus:outline-none focus:ring-2 focus:ring-primary"
      />
    </div>
  </section>

  <section class="py-16">
    <h2 class="text-3xl font-bold text-center">Parcourir par catégorie</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mt-8">
      {#each categories as category}
        <a href="#" class="block bg-gray-50 border border-border rounded-xl p-6 text-center group hover:bg-primary/10 hover:border-primary transition-all duration-300">
          <svelte:component this={category.icon} class="w-12 h-12 mx-auto text-primary group-hover:scale-110 transition-transform" stroke-width={1.5} />
          <h3 class="mt-4 font-bold text-text">{category.name}</h3>
        </a>
      {/each}
    </div>
  </section>

  <section class="py-16">
    <h2 class="text-3xl font-bold text-center">Les plus populaires</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-12">
      {#each popularRecipes as recipe}
        <RecipeCard {recipe} />
      {/each}
    </div>
  </section>

</div>

<style>
  .text-primary { color: var(--color-primary); }
  .text-text { color: var(--color-text); }
  .text-muted { color: var(--color-muted); }
  .border-border { border-color: var(--color-border); }
  .bg-primary\/10 { background-color: rgba(245, 101, 101, 0.1); }
  .focus\:ring-primary:focus {
		--tw-ring-color: var(--color-primary);
	}
</style>