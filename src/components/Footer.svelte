<footer class="bg-white border-t border-border">
  <div class="container mx-auto px-6 py-12">
    <div class="flex flex-col md:flex-row justify-between items-center text-center md:text-left">
      <div>
        <a href="/" class="text-2xl font-bold text-text">
			    AirFryer<span class="text-primary">Japon</span>
		    </a>
        <p class="mt-2 text-sm text-muted">Des recettes saines et savoureuses.</p>
      </div>
      <nav class="mt-6 md:mt-0">
        <ul class="flex space-x-6 font-medium text-sm">
          <li><a href="/" class="hover:text-primary transition-colors">Accueil</a></li>
          <li><a href="/recettes" class="hover:text-primary transition-colors">Recettes</a></li>
          <li><a href="/a-propos" class="hover:text-primary transition-colors">À Propos</a></li>
        </ul>
      </nav>
    </div>
    <div class="mt-8 pt-8 border-t border-border text-center text-sm text-muted">
      <p>&copy; {new Date().getFullYear()} AirFryer Japon. Tous droits réservés.</p>
    </div>
  </div>
</footer>

<style>
  .border-border { border-color: var(--color-border); }
  .text-primary { color: var(--color-primary); }
  .text-text { color: var(--color-text); }
  .text-muted { color: var(--color-muted); }
</style>