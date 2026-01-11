<template>
  <div class="lg:w-1/2">
    <div class="lg:sticky lg:top-32">
      <div class="bg-gradient-to-br from-blue-50 via-blue-100 to-green-50 rounded-xl h-[400px] lg:h-[700px] flex items-center justify-center relative overflow-hidden shadow-xl border-2 border-blue-200">
        <!-- Decorative Background Elements -->
        <div class="absolute top-1/4 left-1/4 w-32 h-32 bg-blue-300 rounded-full opacity-20 animate-pulse"></div>
        <div class="absolute bottom-1/3 right-1/4 w-40 h-40 bg-green-300 rounded-full opacity-20 animate-pulse" style="animation-delay: 1s;"></div>
        <div class="absolute top-1/2 left-1/3 w-24 h-24 bg-purple-300 rounded-full opacity-20 animate-pulse" style="animation-delay: 2s;"></div>
        
        <!-- Property Markers -->
        <div 
          v-for="(property, index) in properties.slice(0, 6)" 
          :key="property.id"
          :style="getMarkerPosition(index)"
          class="absolute transform -translate-x-1/2 -translate-y-1/2 cursor-pointer group"
          @click="selectProperty(property)"
        >
          <div class="relative">
            <!-- Marker Pin -->
            <div class="w-10 h-10 bg-red-500 rounded-full flex items-center justify-center shadow-lg group-hover:scale-125 transition-transform duration-300 border-4 border-white">
              <svg class="w-6 h-6 text-white" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
              </svg>
            </div>
            
            <!-- Property Info Popup -->
            <div class="absolute bottom-full left-1/2 -translate-x-1/2 mb-2 opacity-0 group-hover:opacity-100 transition-opacity duration-300 pointer-events-none">
              <div class="bg-white rounded-lg shadow-xl p-3 min-w-[200px] border-2 border-blue-500">
                <p class="font-bold text-blue-600 text-sm mb-1">{{ property.priceFormatted }}</p>
                <p class="text-xs text-gray-600">{{ property.city }}, {{ property.state }}</p>
                <p class="text-xs text-gray-500 mt-1">{{ property.beds }} bd • {{ property.baths }} ba</p>
              </div>
              <div class="w-3 h-3 bg-white border-r-2 border-b-2 border-blue-500 transform rotate-45 absolute left-1/2 -translate-x-1/2 -bottom-1.5"></div>
            </div>
          </div>
        </div>
        
        <!-- Map Icon (Center) -->
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 z-0">
          <svg class="w-20 h-20 text-blue-400 opacity-30" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/>
          </svg>
        </div>
        
        <!-- Map Controls -->
        <div class="absolute top-4 right-4 flex flex-col gap-2">
          <button 
            @click="zoomIn"
            class="bg-white p-2 rounded-lg shadow-lg hover:bg-blue-50 transition-colors duration-300"
            title="Zoom In"
          >
            <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>
            </svg>
          </button>
          <button 
            @click="zoomOut"
            class="bg-white p-2 rounded-lg shadow-lg hover:bg-blue-50 transition-colors duration-300"
            title="Zoom Out"
          >
            <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 12H4"/>
            </svg>
          </button>
        </div>
        
        <!-- Map Text Overlay -->
        <div class="relative z-10 text-center pointer-events-none">
          <p class="text-gray-600 font-bold text-lg mb-1">Interactive Property Map</p>
          <p class="text-sm text-gray-500">USA • {{ properties.length }} Properties Available</p>
          <p class="text-xs text-gray-400 mt-2">Click on markers to view details</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MapSection',
  props: {
    properties: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      zoomLevel: 1,
      selectedPropertyId: null
    }
  },
  methods: {
    getMarkerPosition(index) {
      // Distribute markers across the map
      const positions = [
        { top: '25%', left: '30%' },
        { top: '40%', left: '65%' },
        { top: '60%', left: '25%' },
        { top: '70%', left: '70%' },
        { top: '35%', left: '50%' },
        { top: '55%', left: '45%' }
      ]
      return positions[index] || { top: '50%', left: '50%' }
    },
    selectProperty(property) {
      this.selectedPropertyId = property.id
      console.log('Selected property:', property)
      // You can emit an event to highlight the property in the list
      this.$emit('property-selected', property.id)
    },
    zoomIn() {
      this.zoomLevel = Math.min(this.zoomLevel + 0.2, 2)
      console.log('Zoom in:', this.zoomLevel)
    },
    zoomOut() {
      this.zoomLevel = Math.max(this.zoomLevel - 0.2, 0.5)
      console.log('Zoom out:', this.zoomLevel)
    }
  }
}
</script>