<template>
  <div class="min-h-screen" style="background: #f7f3ee; font-family: &quot;Georgia&quot;, serif">
    <!-- Header -->
    <header class="sticky top-0 z-40" style="background: #1c1917; border-bottom: 1px solid #292524">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-10">
            <div class="flex flex-wrap items-center justify-between py-3 gap-3">
                <!-- Logo -->
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-full flex items-center justify-center" style="background: #d97706">
                        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5">
                            <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2z" />
                            <path d="M8 12c0-2.21 1.79-4 4-4s4 1.79 4 4-1.79 4-4 4-4-1.79-4-4z" />
                        </svg>
                    </div>

                    <span class="text-lg sm:text-xl font-bold text-[#FAFAF9]">
                    RecipeBook
                    </span>
                </div>

                <!-- Actions -->
                <div class="flex items-center gap-2">
                    <button @click="loadRandomRecipes" class="flex items-center gap-2 px-3 sm:px-5 py-2 rounded-full text-xs sm:text-sm transition-all"
                    style=" background: #292524; color: #d6d3d1; border: 1px solid #44403c;">
                    🎲 <span class="hidden sm:inline">Surprise Me</span>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Hero -->
    <section class="relative overflow-hidden px-4 sm:px-6 lg:px-10" style="background: #1c1917; padding: 60px 0 70px">
      <div class="absolute inset-0 opacity-30" style="background-image: url(&quot;https://www.transparenttextures.com/patterns/asfalt-dark.png&quot;);"></div>

      <div class="absolute -right-24 -top-24 rounded-full opacity-10 hidden sm:block" style="width: 480px; height: 480px; background: radial-gradient(circle, #d97706, transparent 70%);"></div>

      <div class="relative max-w-7xl mx-auto text-center">
        <p class="text-[10px] sm:text-xs tracking-widest uppercase mb-4 text-[#D97706]">
          Est. 2024 · From Every Corner of the World
        </p>

        <h1 class="mb-5 text-3xl sm:text-5xl lg:text-6xl font-bold text-[#FAFAF9] leading-tight">
          Every Meal Tells <br />
          <em class="text-[#D97706]">a Story.</em>
        </h1>

        <p class="text-sm sm:text-base text-[#A8A29E] max-w-md mx-auto leading-relaxed">
          Explore thousands of curated recipes from around the world, crafted
          for curious home cooks.
        </p>

        <!-- Stats -->
        <div class="flex flex-col sm:flex-row items-center justify-center gap-6 sm:gap-10 mt-8">
            <div class="text-center">
                <p class="text-xl sm:text-2xl font-bold text-white">12K+</p>
                <p class="text-xs text-[#78716C] uppercase">Recipes</p>
            </div>

            <div class="hidden sm:block w-px h-6 bg-[#292524]"></div>

            <div class="text-center">
                <p class="text-xl sm:text-2xl font-bold text-white">60+</p>
                <p class="text-xs text-[#78716C] uppercase">Cuisines</p>
            </div>

            <div class="hidden sm:block w-px h-6 bg-[#292524]"></div>

            <div class="text-center">
                <p class="text-xl sm:text-2xl font-bold text-white">Free</p>
                <p class="text-xs text-[#78716C] uppercase">Always</p>
            </div>
        </div>
      </div>
    </section>

    <!-- Main -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-10 py-8 sm:py-12">
      <!-- Search -->
        <SearchFilter :filters="filters"
            @update-filters="updateFilters"
            @search="handleSearch"
        />

        <!-- Loading -->
        <div v-if="loading" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            <RecipeSkeleton v-for="i in 8" :key="i" />
        </div>

      <!-- Results Bar -->
        <div v-else class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6">
            <p class="text-sm text-[#78716C]">
            <span class="font-bold text-base text-[#1C1917]">
                {{ filteredRecipes.length }}
            </span>
            recipes found
            </p>

            <div class="flex items-center gap-1 p-1 rounded-lg bg-[#E7E0D8]">
            <button @click="viewMode = 'grid'" :class="
                viewMode === 'grid'
                    ? 'bg-white shadow text-black'
                    : 'text-gray-500'
                " class="p-2 rounded-md">
                <Squares2X2Icon class="w-4 h-4" />
            </button>

            <button @click="viewMode = 'list'" :class="
                viewMode === 'list'
                    ? 'bg-white shadow text-black'
                    : 'text-gray-500'
                " class="p-2 rounded-md">
                <ListBulletIcon class="w-4 h-4" />
            </button>
            </div>
        </div>

      <!-- Empty -->
        <div v-if="!loading && filteredRecipes.length === 0" class="text-center py-20">
            <p class="text-4xl mb-3">🍽️</p>
            <h3 class="text-lg font-semibold mb-1">No recipes found</h3>
            <p class="text-sm text-gray-500">
            Try another search or click Surprise
            </p>
        </div>

      <!-- Grid -->
        <div v-if="!loading && filteredRecipes.length > 0" :class="
            viewMode === 'grid'
                ? 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6'
                : 'flex flex-col gap-4'
            ">
            <RecipeCard v-for="recipe in filteredRecipes" :key="recipe.id" :recipe="recipe" :viewMode="viewMode" @view-recipe="viewRecipe" />
        </div>
    </main>

    <!-- Modal -->
    <Transition name="fade">
      <div v-if="selectedRecipe" class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-6" style="background: rgba(28, 25, 23, 0.75); backdrop-filter: blur(4px)" @click.self="selectedRecipe = null">
        <Transition name="slide-up">
          <div class="w-full max-w-4xl max-h-[90vh] overflow-y-auto rounded-xl sm:rounded-2xl">
            <RecipeDetail :recipe="selectedRecipe" @close="selectedRecipe = null" />
          </div>
        </Transition>
      </div>
    </Transition>
  </div>

  <Footer />
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { Squares2X2Icon, ListBulletIcon } from "@heroicons/vue/24/outline";
import RecipeCard from "./components/RecipeCard.vue";
import RecipeDetail from "./components/RecipeDetail.vue";
import SearchFilter from "./components/SearchFilter.vue";
import Footer from "./components/Footer.vue";
import type { Recipe, RecipeFilters } from "./types/recipe";
import { MealDBService } from "./services/mealdb";
import RecipeSkeleton from "./components/RecipeSkeleton.vue";

const recipes = ref<Recipe[]>([]);
const userRecipes = ref<Recipe[]>([]);
const selectedRecipe = ref<Recipe | null>(null);
const viewMode = ref<"grid" | "list">("grid");
const loading = ref(false);

const filters = ref<RecipeFilters>({
  search: "",
  category: "All",
  difficulty: "All",
  maxCookTime: 120,
});

const allRecipes = computed(() => [...recipes.value, ...userRecipes.value]);

const filteredRecipes = computed(() => {
  return allRecipes.value.filter((recipe) => {
    const matchesSearch =
      filters.value.search === "" ||
      recipe.title.toLowerCase().includes(filters.value.search.toLowerCase()) ||
      recipe.description
        .toLowerCase()
        .includes(filters.value.search.toLowerCase()) ||
      recipe.ingredients.some((i) =>
        i.name.toLowerCase().includes(filters.value.search.toLowerCase()),
      ) ||
      recipe.tags.some((t) =>
        t.toLowerCase().includes(filters.value.search.toLowerCase()),
      );
    const matchesCategory =
      filters.value.category === "All" ||
      recipe.category === filters.value.category;
    const matchesDifficulty =
      filters.value.difficulty === "All" ||
      recipe.difficulty === filters.value.difficulty;
    const matchesCookTime =
      filters.value.maxCookTime === 120 ||
      recipe.cookTime + recipe.prepTime <= filters.value.maxCookTime;
    return (
      matchesSearch && matchesCategory && matchesDifficulty && matchesCookTime
    );
  });
});

const viewRecipe = (recipe: Recipe) => {
  selectedRecipe.value = recipe;
};
const updateFilters = (newFilters: RecipeFilters) => {
  filters.value = { ...newFilters };
};

const handleSearch = async (searchTerm: string) => {
  if (searchTerm.trim()) {
    loading.value = true;
    try {
      recipes.value = await MealDBService.searchMeals(searchTerm);
    } finally {
      loading.value = false;
    }
  }
};

const loadRandomRecipes = async () => {
  loading.value = true;
  try {
    recipes.value = await MealDBService.getRandomMeals(12);
    filters.value.search = "";
  } finally {
    loading.value = false;
  }
};


onMounted(() => {
  loadRandomRecipes();
});
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.slide-up-enter-active {
  transition:
    transform 0.3s cubic-bezier(0.16, 1, 0.3, 1),
    opacity 0.25s ease;
}
.slide-up-enter-from {
  transform: translateY(24px);
  opacity: 0;
}


</style>
