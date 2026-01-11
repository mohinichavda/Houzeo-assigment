<template>
  <div 
    :id="`property-${property.id}`"
    class="bg-white rounded-lg overflow-hidden shadow hover:shadow-xl transition-all duration-300"
  >
    <!-- Image Section -->
    <div 
      class="relative h-52 group cursor-pointer overflow-hidden"
      @mouseenter="showControls = true"
      @mouseleave="showControls = false"
    >
      <!-- Main Image -->
      <img
        :src="property.images[currentIndex]"
        :alt="property.type"
        class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
        loading="lazy"
      />

      <!-- Days Badge (Top Left) -->
      <div class="absolute top-2.5 left-2.5 bg-white/95 backdrop-blur-sm px-2.5 py-1 rounded text-xs font-medium text-gray-700 shadow-sm">
        {{ property.daysOnMarket }} days on Houzeo
      </div>

      <!-- Heart Icon (Top Right) -->
      <button
        @click.stop="toggleFavorite"
        class="absolute top-2.5 right-2.5 bg-white/95 backdrop-blur-sm p-1.5 rounded-full hover:scale-110 transition-all duration-300 shadow-sm group/heart"
      >
        <svg 
          :class="[
            'w-5 h-5 transition-all duration-300',
            isFavorite ? 'fill-red-500 text-red-500' : 'fill-none text-gray-700',
            'group-hover/heart:animate-pulse'
          ]"
          stroke="currentColor"
          stroke-width="2"
          viewBox="0 0 24 24"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/>
        </svg>
      </button>

      <!-- Navigation Arrows (Show on Hover) -->
      <template v-if="property.images.length > 1">
        <button
          v-show="showControls"
          @click.stop="prevImage"
          class="absolute left-2 top-1/2 -translate-y-1/2 bg-white/90 hover:bg-white p-2 rounded-full shadow-lg transition-all duration-300"
        >
          <svg class="w-5 h-5 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"/>
          </svg>
        </button>
        
        <button
          v-show="showControls"
          @click.stop="nextImage"
          class="absolute right-2 top-1/2 -translate-y-1/2 bg-white/90 hover:bg-white p-2 rounded-full shadow-lg transition-all duration-300"
        >
          <svg class="w-5 h-5 text-gray-800" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/>
          </svg>
        </button>
      </template>

      <!-- Bullet Indicators (Show on Hover) -->
      <div 
        v-if="property.images.length > 1"
        v-show="showControls"
        class="absolute bottom-2.5 left-1/2 -translate-x-1/2 flex gap-1.5"
      >
        <button
          v-for="(img, idx) in property.images"
          :key="idx"
          @click.stop="goToImage(idx)"
          :class="[
            'h-1.5 rounded-full transition-all duration-300',
            idx === currentIndex ? 'bg-white w-6' : 'bg-white/60 hover:bg-white/80 w-1.5'
          ]"
        ></button>
      </div>
    </div>

    <!-- Content Section -->
    <div class="p-4">
      <!-- Property Type Badge -->
      <div class="mb-2">
        <span class="inline-flex items-center gap-1 text-xs text-green-700 bg-green-50 px-2 py-1 rounded font-medium">
          <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 20 20">
            <path d="M10.707 2.293a1 1 0 00-1.414 0l-7 7a1 1 0 001.414 1.414L4 10.414V17a1 1 0 001 1h2a1 1 0 001-1v-2a1 1 0 011-1h2a1 1 0 011 1v2a1 1 0 001 1h2a1 1 0 001-1v-6.586l.293.293a1 1 0 001.414-1.414l-7-7z"/>
          </svg>
          {{ property.type }}
        </span>
      </div>

      <!-- Price -->
      <h3 class="text-2xl font-bold text-gray-900 mb-3">{{ property.priceFormatted }}</h3>

      <!-- Property Details -->
      <div class="flex items-center gap-4 text-sm text-gray-600 mb-3 pb-3 border-b border-gray-200">
        <div class="flex items-center gap-1">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/>
          </svg>
          <span class="font-semibold text-gray-900">{{ property.beds }}</span>
          <span>beds</span>
        </div>
        <div class="flex items-center gap-1">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 14v3m4-3v3m4-3v3M3 21h18M3 10h18M3 7l9-4 9 4M4 10h16v11H4V10z"/>
          </svg>
          <span class="font-semibold text-gray-900">{{ property.baths }}</span>
          <span>baths</span>
        </div>
        <div class="flex items-center gap-1">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"/>
          </svg>
          <span class="font-semibold text-gray-900">{{ property.sqft }}</span>
          <span>sqft</span>
        </div>
      </div>

      <!-- Address -->
      <p class="text-sm text-gray-700">{{ property.address }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PropertyCard',
  props: {
    property: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      currentIndex: 0,
      isFavorite: false,
      showControls: false
    }
  },
  methods: {
    nextImage() {
      this.currentIndex = (this.currentIndex + 1) % this.property.images.length
    },
    prevImage() {
      this.currentIndex = (this.currentIndex - 1 + this.property.images.length) % this.property.images.length
    },
    goToImage(index) {
      this.currentIndex = index
    },
    toggleFavorite() {
      this.isFavorite = !this.isFavorite
      this.$emit('favorite-toggled', {
        propertyId: this.property.id,
        isFavorite: this.isFavorite
      })
    }
  }
}
</script>

<style scoped>
@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.05);
  }
}
</style>