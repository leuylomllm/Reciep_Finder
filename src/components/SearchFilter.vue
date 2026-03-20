<template>
  <div class="mb-8 sm:mb-10 rounded-2xl overflow-hidden bg-white border border-[#E7E0D8] shadow-sm">
    <!-- Top search row -->
    <div class="p-4 sm:p-5 border-b border-[#F7F3EE]">
      <div class="flex flex-col sm:flex-row gap-3">
        <!-- Search Input -->
        <div class="relative flex-1">
          <MagnifyingGlassIcon
            class="absolute left-3 sm:left-4 top-1/2 -translate-y-1/2 w-4 h-4 text-[#A8A29E]"
          />

          <input
            v-model="localFilters.search"
            type="text"
            placeholder="Search recipes..."
            class="w-full pl-10 sm:pl-11 pr-4 py-2.5 sm:py-3 text-sm rounded-xl outline-none transition"
            style="background: #f7f3ee"
            @input="handleSearchInput"
            @keyup.enter="performSearch"
          />
        </div>

        <!-- Button -->
        <button
          @click="performSearch"
          :disabled="!localFilters.search.trim()"
          class="w-full sm:w-auto px-5 py-2.5 sm:py-3 text-sm font-semibold rounded-xl transition"
          :class="
            localFilters.search.trim()
              ? 'bg-[#1C1917] text-white'
              : 'bg-gray-300 text-gray-500 cursor-not-allowed'
          "
        >
          Search
        </button>
      </div>
    </div>

    <!-- Filters -->
    <div class="px-4 sm:px-5 py-4 flex flex-col gap-4">
      <!-- Label -->
      <span class="text-xs font-semibold uppercase text-[#A8A29E]">
        Filter by
      </span>

      <!-- Category -->
      <div class="flex flex-wrap gap-2">
        <button
          v-for="category in categories"
          :key="category"
          @click="
            localFilters.category = category;
            updateFilters();
          "
          class="px-3 py-1.5 rounded-full text-xs transition"
          :class="
            localFilters.category === category
              ? 'bg-[#1C1917] text-white'
              : 'bg-[#F7F3EE] text-[#78716C]'
          "
        >
          {{ category }}
        </button>
      </div>

      <!-- Row: Difficulty + Clear -->
      <div class="flex flex-col sm:flex-row sm:items-center gap-3">
        <!-- Difficulty -->
        <div class="relative w-full sm:w-auto">
          <select
            v-model="localFilters.difficulty"
            @change="updateFilters"
            class="w-full sm:w-auto appearance-none text-xs px-3 py-2 rounded-full bg-[#F7F3EE]"
          >
            <option v-for="d in difficulties" :key="d" :value="d">
              {{ d === "All" ? "Any Difficulty" : d }}
            </option>
          </select>

          <svg
            class="absolute right-2 top-1/2 -translate-y-1/2 w-3 h-3 text-[#A8A29E]"
          >
            <path
              stroke="currentColor"
              stroke-width="2"
              d="M19 9l-7 7-7-7"
              fill="none"
            />
          </svg>
        </div>

        <!-- Clear -->
        <button
          v-if="hasActiveFilters"
          @click="clearFilters"
          class="sm:ml-auto text-xs px-3 py-1.5 rounded-full bg-red-50 text-red-700"
        >
          Clear filters
        </button>
      </div>
    </div>

    <!-- Active Chips -->
    <div v-if="hasActiveFilters" class="px-4 sm:px-5 pb-4 flex flex-wrap gap-2">
      <span
        v-if="localFilters.search"
        class="text-xs px-2 py-1 rounded-full bg-yellow-50 text-yellow-800 border border-yellow-200"
      >
        "{{ localFilters.search }}"
      </span>

      <span
        v-if="localFilters.difficulty !== 'All'"
        class="text-xs px-2 py-1 rounded-full bg-yellow-50 text-yellow-800 border border-yellow-200"
      >
        {{ localFilters.difficulty }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from "vue";
import { MagnifyingGlassIcon } from "@heroicons/vue/24/outline";
import type { RecipeFilters } from "../types/recipe";
import { categories, difficulties } from "../data/recipes";

const props = defineProps<{ filters: RecipeFilters }>();
const emit = defineEmits<{
  "update-filters": [filters: RecipeFilters];
  search: [searchTerm: string];
}>();

const localFilters = ref<RecipeFilters>({ ...props.filters });

const hasActiveFilters = computed(
  () =>
    localFilters.value.search !== "" ||
    localFilters.value.category !== "All" ||
    localFilters.value.difficulty !== "All" ||
    localFilters.value.maxCookTime < 120,
);

const handleSearchInput = () => {
  emit("update-filters", { ...localFilters.value });
};
const performSearch = () => {
  if (localFilters.value.search.trim())
    emit("search", localFilters.value.search);
};
const updateFilters = () => {
  emit("update-filters", { ...localFilters.value });
};
const clearFilters = () => {
  localFilters.value = {
    search: "",
    category: "All",
    difficulty: "All",
    maxCookTime: 120,
  };
  updateFilters();
};

watch(
  () => props.filters,
  (v) => {
    localFilters.value = { ...v };
  },
  { deep: true },
);
</script>

<script lang="ts">
export default {
  name: "SearchFilter"
};
</script>
