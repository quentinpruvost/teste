<script>
	import { Search, User } from 'lucide-svelte';
</script>

<header class="sticky top-0 z-50 bg-background border-b border-border">
	<div class="container mx-auto px-6 h-20 flex items-center justify-between">
		<a href="/" class="text-3xl font-bold text-text">
			AirFryer<span class="text-primary">Japon</span>
		</a>

		<div class="relative w-full max-w-xl hidden md:block">
			<Search class="absolute left-4 top-1/2 -translate-y-1/2 text-muted" size={20} />
			<input
				type="text"
				placeholder="Je cherche une recette, un ingrédient..."
				class="w-full bg-gray-100 border border-transparent rounded-full py-3 pl-12 pr-4 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent"
			/>
		</div>

		<a
			href="/connexion"
			class="flex items-center gap-2 font-bold text-sm bg-primary text-white px-5 py-3 rounded-full hover:opacity-80 transition-opacity"
		>
			<User size={16} />
			<span>Connexion</span>
		</a>
	</div>

	<nav class="border-t border-border">
		<ul class="container mx-auto px-6 h-12 flex items-center justify-center gap-x-10">
			<li><a href="/" class="nav-link">Accueil</a></li>
			<li><a href="/recettes" class="nav-link">Recettes</a></li>
			<li><a href="/a-propos" class="nav-link">À Propos</a></li>
			<li><a href="/conseils" class="nav-link">Conseils</a></li>
		</ul>
	</nav>
</header>

<style>
	.bg-background { background-color: var(--color-background); }
	.border-border { border-color: var(--color-border); }
	.text-primary { color: var(--color-primary); }
	.text-text { color: var(--color-text); }
	.text-muted { color: var(--color-muted); }
	.focus\:ring-primary:focus {
		--tw-ring-color: var(--color-primary);
	}

	/* === CORRECTION ICI === */
	.nav-link {
		font-weight: 700;
		font-size: 0.875rem; /* 14px */
		color: var(--color-text);
		position: relative;
		transition: color 0.3s ease-in-out;
	}

	.nav-link:hover {
		color: var(--color-primary);
	}

	.nav-link::after {
		content: '';
		position: absolute;
		bottom: -4px;
		left: 0;
		width: 0;
		height: 2px; /* Ajusté pour une ligne plus fine et élégante */
		background-color: var(--color-primary);
		transition: width 0.3s ease-in-out;
	}

	.nav-link:hover::after {
		width: 100%;
	}
</style>