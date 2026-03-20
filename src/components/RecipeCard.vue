<script setup lang="ts">
    import { ClockIcon, UsersIcon } from '@heroicons/vue/24/outline';
    import type { Recipe } from '../types/recipe';

    defineProps<{
        recipe: Recipe;
        viewMode?: 'grid' | 'list';
        isFavorite?: boolean; 
    }>();

    defineEmits<{
        'view-recipe': [recipe: Recipe];
        'toggle-favorite': [id: number]; 
    }>();



    const difficultyConfig: Record<string, { bg: string; color: string; dot: string }> = {
        Easy:   { bg: '#ECFDF5', color: '#065F46', dot: '#10B981' },
        Medium: { bg: '#FFFBEB', color: '#92400E', dot: '#F59E0B' },
        Hard:   { bg: '#FEF2F2', color: '#991B1B', dot: '#EF4444' },
    };
</script>

<template>
    <div v-if="viewMode === 'list'" class="group flex flex-col sm:flex-row rounded-2xl overflow-hidden border border-[#E7E0D8] bg-white transition">
        <div class="w-full sm:w-[220px] h-48 sm:h-auto">
            <img :src="recipe.image" class="w-full h-full object-cover" />
        </div>
        <div class="flex flex-col justify-between p-4 sm:p-6 flex-1">
            <div>
                <!-- Badges -->
                <div class="flex flex-wrap gap-2 mb-2">
                <span class="text-xs px-2 py-1 rounded-full bg-[#F7F3EE] text-[#78716C]">
                    {{ recipe.category }}
                </span>

                <span class="text-xs px-2 py-1 rounded-full"
                    :style="`background:${difficultyConfig[recipe.difficulty]?.bg}; color:${difficultyConfig[recipe.difficulty]?.color}`">
                    {{ recipe.difficulty }}
                </span>
                </div>

                <h3 class="font-bold text-base sm:text-lg mb-1">
                {{ recipe.title }}
                </h3>

                <p class="text-sm text-gray-500 mb-3 line-clamp-2">
                {{ recipe.description }}
                </p>
            </div>
            <!-- Footer -->
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">

                <div class="flex gap-4 text-sm text-gray-500">
                <span class="flex items-center gap-1">
                    <ClockIcon class="w-4 h-4" />
                    {{ recipe.cookTime + recipe.prepTime }}m
                </span>
                <span class="flex items-center gap-1">
                    <UsersIcon class="w-4 h-4" />
                    {{ recipe.servings }}
                </span>
                </div>

                <button @click="$emit('view-recipe', recipe)" class="w-full sm:w-auto px-4 py-2 text-sm rounded-full bg-[#1C1917] text-white">
                View Recipe
                </button>

            </div>
        </div>
    </div>
    <div v-else class="group flex flex-col rounded-2xl overflow-hidden border border-[#E7E0D8] bg-white">
        <!-- Image -->
        <div class="h-40 sm:h-48">
            <img :src="recipe.image" class="w-full h-full object-cover" />
        </div>

        <div class="p-4 sm:p-5 flex flex-col flex-1">
            <h3 class="font-bold text-sm sm:text-base mb-1">
                {{ recipe.title }}
            </h3>
            <p class="text-xs sm:text-sm text-gray-500 mb-3 line-clamp-2 flex-1">
                {{ recipe.description }}
            </p>
            <div class="flex items-center justify-between text-xs sm:text-sm">
                <span class="flex items-center gap-1 text-gray-500">
                    <UsersIcon class="w-4 h-4" />
                    {{ recipe.servings }}
                </span>

                <button @click="$emit('view-recipe', recipe)" class="px-3 py-1.5 rounded-full bg-[#1C1917] text-white text-xs">
                    View
                </button>
            </div>
        </div>
    </div>
</template>