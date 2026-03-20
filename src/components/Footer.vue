<template>
   <footer style="background: #1C1917; font-family: 'Georgia', serif;">

    <!-- Top section -->
    <div class="max-w-7xl mx-auto px-6 lg:px-10 pt-14 pb-10">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-12">

        <!-- Brand -->
        <div class="md:col-span-1">
          <div class="flex items-center gap-3 mb-4">
            <div class="w-9 h-9 rounded-full flex items-center justify-center flex-shrink-0" style="background: #D97706;">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5">
                <circle cx="12" cy="12" r="10"/>
                <circle cx="12" cy="12" r="4"/>
              </svg>
            </div>
            <span style="font-size: 1.3rem; font-weight: 700; color: #FAFAF9; letter-spacing: -0.02em;">RecipeBook</span>
          </div>
          <p style="color: #78716C; line-height: 1.7; font-size: 0.9rem; max-width: 260px;">
            Discover, cook, and share extraordinary recipes from every corner of the world.
          </p>

          <!-- Social -->
          <div class="flex gap-3 mt-6">
            <a
              v-for="social in socials"
              :key="social.name"
              href="#"
              class="flex items-center justify-center w-9 h-9 rounded-full transition-all duration-200"
              style="background: #292524; color: #78716C;"
              onmouseover="this.style.background='#D97706'; this.style.color='white';"
              onmouseout="this.style.background='#292524'; this.style.color='#78716C';"
              :title="social.name"
            >
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24" v-html="social.icon"></svg>
            </a>
          </div>
        </div>

        <!-- Quick categories -->
        <div>
          <h4 class="text-xs font-semibold uppercase tracking-widest mb-5" style="color: #D97706; letter-spacing: 0.15em;">Explore</h4>
          <ul class="space-y-3">
            <li v-for="link in exploreLinks" :key="link">
              <a href="#" class="text-sm transition-colors duration-200" style="color: #78716C;"
                 onmouseover="this.style.color='#FAFAF9'"
                 onmouseout="this.style.color='#78716C'">
                {{ link }}
              </a>
            </li>
          </ul>
        </div>

        <!-- Newsletter -->
        <div>
          <h4 class="text-xs font-semibold uppercase tracking-widest mb-5" style="color: #D97706; letter-spacing: 0.15em;">Stay Inspired</h4>
          <p style="color: #78716C; font-size: 0.875rem; line-height: 1.6; margin-bottom: 1rem;">
            Weekly recipes and cooking tips straight to your inbox. No spam, ever.
          </p>
          <div class="flex rounded-xl overflow-hidden" style="border: 1px solid #292524;">
            <input
              type="email"
              placeholder="your@email.com"
              class="flex-1 px-4 py-2.5 text-sm outline-none"
              style="background: #292524; color: #D6D3D1; font-family: 'Georgia', serif;"
            />
            <button
              class="px-4 py-2.5 text-sm font-semibold transition-all duration-200 flex-shrink-0"
              style="background: #D97706; color: white;"
              onmouseover="this.style.background='#B45309'"
              onmouseout="this.style.background='#D97706'"
            >
              Subscribe
            </button>
          </div>
          <p class="mt-2 text-xs" style="color: #57534E;">We respect your privacy. Unsubscribe anytime.</p>
        </div>
      </div>
    </div>

    <!-- Divider -->
    <div style="border-top: 1px solid #292524;"></div>

    <!-- Bottom bar -->
    <div class="max-w-7xl mx-auto px-6 lg:px-10 py-5 flex flex-col sm:flex-row items-center justify-between gap-3">
      <p style="color: #57534E; font-size: 0.8rem;">
        © {{ new Date().getFullYear() }} RecipeBook. All rights reserved. Powered by TheMealDB.
      </p>
      <div class="flex gap-5">
        <a
          v-for="link in legalLinks"
          :key="link"
          href="#"
          class="text-xs transition-colors duration-200"
          style="color: #57534E;"
          onmouseover="this.style.color='#A8A29E'"
          onmouseout="this.style.color='#57534E'"
        >{{ link }}</a>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
const exploreLinks = ['All Recipes', 'Popular This Week', 'Quick & Easy', 'Vegetarian', 'Asian Cuisine', 'Desserts & Baking'];
const legalLinks = ['Privacy Policy', 'Terms of Service', 'Cookie Policy'];

const socials = [
  {
    name: 'Facebook',
    icon: `<path fill-rule="evenodd" d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd"/>`
  },
  {
    name: 'Instagram',
    icon: `<path fill-rule="evenodd" d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.416 1.363.465 2.427.048 1.067.06 1.407.06 4.123v.08c0 2.643-.012 2.987-.06 4.043-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.416-2.427.465-1.067.048-1.407.06-4.123.06h-.08c-2.643 0-2.987-.012-4.043-.06-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.416-1.363-.465-2.427-.047-1.024-.06-1.379-.06-3.808v-.63c0-2.43.013-2.784.06-3.808.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363-.416 2.427-.465C8.901 2.013 9.256 2 11.685 2h.63zm-.081 1.802h-.468c-2.456 0-2.784.011-3.807.058-.975.045-1.504.207-1.857.344-.467.182-.8.398-1.15.748-.35.35-.566.683-.748 1.15-.137.353-.3.882-.344 1.857-.047 1.023-.058 1.351-.058 3.807v.468c0 2.456.011 2.784.058 3.807.045.975.207 1.504.344 1.857.182.466.399.8.748 1.15.35.35.683.566 1.15.748.353.137.882.3 1.857.344 1.054.048 1.37.058 4.041.058h.08c2.597 0 2.917-.01 3.96-.058.976-.045 1.505-.207 1.858-.344.466-.182.8-.398 1.15-.748.35-.35.566-.683.748-1.15.137-.353.3-.882.344-1.857.048-1.055.058-1.37.058-4.041v-.08c0-2.597-.01-2.917-.058-3.96-.045-.976-.207-1.505-.344-1.858a3.097 3.097 0 00-.748-1.15 3.098 3.098 0 00-1.15-.748c-.353-.137-.882-.3-1.857-.344-1.023-.047-1.351-.058-3.807-.058zM12 6.865a5.135 5.135 0 110 10.27 5.135 5.135 0 010-10.27zm0 1.802a3.333 3.333 0 100 6.666 3.333 3.333 0 000-6.666zm5.338-3.205a1.2 1.2 0 110 2.4 1.2 1.2 0 010-2.4z" clip-rule="evenodd"/>`
  },
  {
    name: 'Twitter / X',
    icon: `<path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.742l7.737-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>`
  },
];
</script>