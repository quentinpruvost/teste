<script lang="ts">
  import type { Recipe } from '$lib/types/recipe';
  import { Star, Heart, PlayCircle } from 'lucide-svelte';

  let { recipe }: { recipe: Recipe } = $props();

  function getStarRatingText(rating: number) {
    return `${rating} étoiles sur 5`;
  }
</script>

<div class="recipe-card text-left">
  <a href="#" class="block group relative">
    <div class="card-content relative h-64 bg-white shadow-lg overflow-hidden transition-all duration-300 group-hover:shadow-xl group-hover:-translate-y-1">
      <img src={recipe.image} alt={recipe.name} class="w-full h-full object-cover" />

      <div class="absolute inset-x-0 bottom-0 pt-16 pb-5 px-6 text-white z-10 bg-gradient-to-t from-black/80 to-transparent">
        <h3 class="text-xl font-bold">{recipe.name}</h3>
        <div class="mt-1 flex items-center gap-2">
          <div class="flex items-center text-yellow-400" role="img" aria-label={getStarRatingText(recipe.rating)}>
            {#each { length: 5 } as _, i}
              <Star size={18} class={i < Math.round(recipe.rating) ? 'fill-current' : 'fill-transparent stroke-current'} />
            {/each}
          </div>
          <span class="text-sm font-semibold">{recipe.rating}/5</span>
          <span class="text-sm">({recipe.reviews} avis)</span>
        </div>
      </div>

      <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center z-20">
        <PlayCircle class="text-white" size={64} stroke-width={1.5}/>
      </div>

      <button class="absolute top-4 right-4 bg-white/80 backdrop-blur-sm rounded-full p-2 shadow-sm hover:bg-white transition-all z-30">
        <Heart class="text-primary" size={20} />
      </button>
    </div>
  </a>
</div>

<style>
  /* === LA MAGIE EST ICI === */
  .card-content {
    /* On utilise clip-path pour créer une forme personnalisée avec des coins très doux */
    clip-path: inset(0 0 0 0 round 24px); 
    /* Le border-radius de Tailwind est souvent insuffisant pour cet effet */
  }

  .text-primary { color: var(--color-primary); }
  .text-yellow-400 { color: #FACC15; }
  .fill-current { fill: currentColor; }
  .stroke-current { stroke: currentColor; }
</style>