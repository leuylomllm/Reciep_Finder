<template>
  <div style="background: #F7F3EE; border-radius: 1.25rem; overflow: hidden; font-family: 'Georgia', serif;">

    <!-- Hero Image -->
    <div class="relative" style="height: 320px;">
      <img
        :src="recipe.image"
        :alt="recipe.title"
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0" style="background: linear-gradient(to top, rgba(28,25,23,0.85) 0%, rgba(28,25,23,0.1) 60%, transparent 100%);"></div>

      <!-- Close button -->
      <button
        @click="$emit('close')"
        class="absolute top-4 right-4 flex items-center justify-center w-9 h-9 rounded-full transition-all duration-200"
        style="background: rgba(255,255,255,0.15); backdrop-filter: blur(8px); color: white; border: 1px solid rgba(255,255,255,0.2);"
        onmouseover="this.style.background='rgba(255,255,255,0.3)'"
        onmouseout="this.style.background='rgba(255,255,255,0.15)'"
      >
        <XMarkIcon class="w-5 h-5" />
      </button>

      <!-- Area badge -->
      <div v-if="recipe.area" class="absolute top-4 left-4">
        <span class="text-xs font-semibold px-3 py-1.5 rounded-full" style="background: #D97706; color: white; letter-spacing: 0.05em;">
          🌍 {{ recipe.area }} Cuisine
        </span>
      </div>

      <!-- Title overlay -->
      <div class="absolute bottom-0 left-0 right-0 p-6">
        <div class="flex flex-wrap gap-2 mb-3">
          <span class="text-xs px-2.5 py-1 rounded-full" style="background: rgba(255,255,255,0.15); color: rgba(255,255,255,0.9); backdrop-filter: blur(4px);">
            {{ recipe.category }}
          </span>
          <span
            class="text-xs font-semibold px-2.5 py-1 rounded-full"
            :style="`background: ${difficultyConfig[recipe.difficulty]?.bg || '#F7F3EE'}; color: ${difficultyConfig[recipe.difficulty]?.color || '#78716C'};`"
          >
            {{ recipe.difficulty }}
          </span>
        </div>
        <h1 style="font-size: clamp(1.5rem, 4vw, 2.2rem); font-weight: 700; color: white; line-height: 1.2; letter-spacing: -0.02em;">
          {{ recipe.title }}
        </h1>
        <p style="color: rgba(255,255,255,0.75); margin-top: 0.5rem; font-size: 0.95rem; line-height: 1.5;">
          {{ recipe.description }}
        </p>
      </div>
    </div>

    <!-- Stats Bar -->
    <div class="grid grid-cols-4" style="background: #1C1917;">
      <div
        v-for="(stat, i) in stats"
        :key="i"
        class="flex flex-col items-center justify-center py-4 gap-1"
        :style="i < 3 ? 'border-right: 1px solid #292524;' : ''"
      >
        <component :is="stat.icon" class="w-4 h-4 mb-0.5" :style="`color: ${stat.color};`" />
        <p style="font-size: 1rem; font-weight: 700; color: #FAFAF9;">{{ stat.value }}</p>
        <p style="font-size: 0.65rem; color: #78716C; text-transform: uppercase; letter-spacing: 0.1em;">{{ stat.label }}</p>
      </div>
    </div>

    <!-- Body -->
    <div class="p-6 md:p-8">
      <div class="grid md:grid-cols-2 gap-8">

        <!-- Ingredients -->
        <div>
          <div class="flex items-center gap-3 mb-5">
            <div class="w-1 h-6 rounded-full" style="background: #D97706;"></div>
            <h2 style="font-size: 1.35rem; font-weight: 700; color: #1C1917; letter-spacing: -0.02em;">Ingredients</h2>
          </div>
          <ul class="space-y-2">
            <li
              v-for="ingredient in recipe.ingredients"
              :key="ingredient.id"
              class="flex items-center gap-3 px-4 py-3 rounded-xl transition-colors duration-150"
              style="background: white; border: 1px solid #E7E0D8;"
              onmouseover="this.style.borderColor='#D97706'; this.style.background='#FFFBEB';"
              onmouseout="this.style.borderColor='#E7E0D8'; this.style.background='white';"
            >
              <div class="w-2 h-2 rounded-full flex-shrink-0" style="background: #D97706;"></div>
              <span style="font-weight: 600; color: #1C1917; font-size: 0.9rem;">{{ ingredient.amount }} {{ ingredient.unit }}</span>
              <span style="color: #78716C; font-size: 0.9rem; margin-left: 0.25rem;">{{ ingredient.name }}</span>
            </li>
          </ul>
        </div>

        <!-- Instructions -->
        <div>
          <div class="flex items-center gap-3 mb-5">
            <div class="w-1 h-6 rounded-full" style="background: #D97706;"></div>
            <h2 style="font-size: 1.35rem; font-weight: 700; color: #1C1917; letter-spacing: -0.02em;">Instructions</h2>
          </div>
          <ol class="space-y-4">
            <li
              v-for="(instruction, index) in recipe.instructions"
              :key="index"
              class="flex gap-4"
            >
              <span
                class="flex-shrink-0 w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold mt-0.5"
                style="background: #1C1917; color: #FAFAF9;"
              >
                {{ index + 1 }}
              </span>
              <p style="color: #44403C; line-height: 1.7; font-size: 0.92rem; padding-top: 0.1rem;">
                {{ instruction }}
              </p>
            </li>
          </ol>
        </div>
      </div>

      <!-- Tags + Links -->
      <div class="mt-8 pt-6" style="border-top: 1px solid #E7E0D8;">
        <div class="flex flex-wrap gap-2 mb-4">
          <span
            v-for="tag in recipe.tags"
            :key="tag"
            class="text-xs px-3 py-1.5 rounded-full"
            style="background: white; color: #78716C; border: 1px solid #E7E0D8;"
          >#{{ tag }}</span>
        </div>

        <div v-if="recipe.source || recipe.youtube" class="flex flex-wrap gap-3">
          <a
            v-if="recipe.source"
            :href="recipe.source"
            target="_blank"
            class="flex items-center gap-2 text-sm font-semibold px-4 py-2 rounded-full transition-all duration-200"
            style="background: #F7F3EE; color: #1C1917; border: 1px solid #E7E0D8;"
            onmouseover="this.style.background='#1C1917'; this.style.color='white';"
            onmouseout="this.style.background='#F7F3EE'; this.style.color='#1C1917';"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
            View Full Recipe
          </a>
          <a
            v-if="recipe.youtube"
            :href="recipe.youtube"
            target="_blank"
            class="flex items-center gap-2 text-sm font-semibold px-4 py-2 rounded-full transition-all duration-200"
            style="background: #FEE2E2; color: #991B1B;"
            onmouseover="this.style.background='#EF4444'; this.style.color='white';"
            onmouseout="this.style.background='#FEE2E2'; this.style.color='#991B1B';"
          >
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 00-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 00.502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 002.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 002.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
            Watch Video
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { XMarkIcon, ClockIcon, FireIcon, UsersIcon, ChartBarIcon } from '@heroicons/vue/24/outline';
import type { Recipe } from '../types/recipe';

const props = defineProps<{ recipe: Recipe }>();
defineEmits<{ close: [] }>();

const difficultyConfig: Record<string, { bg: string; color: string }> = {
  Easy:   { bg: '#ECFDF5', color: '#065F46' },
  Medium: { bg: '#FFFBEB', color: '#92400E' },
  Hard:   { bg: '#FEF2F2', color: '#991B1B' },
};

const stats = computed(() => [
  { icon: ClockIcon,    label: 'Prep',       value: `${props.recipe.prepTime}m`,                        color: '#D97706' },
  { icon: FireIcon,     label: 'Cook',       value: `${props.recipe.cookTime}m`,                        color: '#EF4444' },
  { icon: UsersIcon,    label: 'Servings',   value: String(props.recipe.servings),                      color: '#3B82F6' },
  { icon: ChartBarIcon, label: 'Difficulty', value: props.recipe.difficulty,                            color: '#8B5CF6' },
]);
</script>