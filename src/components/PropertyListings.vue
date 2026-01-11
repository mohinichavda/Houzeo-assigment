<template>
  <div class="lg:w-1/2 w-full">
    <!-- Header -->
    <div class="mb-3">
      <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2 mb-2">
        <!-- Title -->
        <div>
          <h2 class="text-base font-semibold text-gray-900">
            {{ location }} real estate & homes for sale
          </h2>
          <p class="text-sm text-gray-600 mt-0.5">{{ properties.length }} Homes</p>
        </div>

        <!-- Sort Dropdown -->
        <div class="flex items-center gap-2">
          <span class="text-sm text-gray-600">Sort by:</span>
          <div class="relative">
            <select 
              v-model="sortBy"
              class="h-8 pl-3 pr-7 text-sm border border-gray-300 rounded appearance-none bg-white focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300 cursor-pointer font-medium"
            >
              <option value="newest">New Listing</option>
              <option value="price-low">Price (Low to High)</option>
              <option value="price-high">Price (High to Low)</option>
              <option value="beds">Bedrooms</option>
              <option value="sqft">Square Footage</option>
            </select>
            <svg class="w-3.5 h-3.5 absolute right-2 top-1/2 -translate-y-1/2 pointer-events-none text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </div>
        </div>
      </div>
    </div>

    <!-- Property Cards -->
    <div class="space-y-4 overflow-y-auto max-h-[calc(100vh-200px)] pr-2 custom-scrollbar">
      <PropertyCard
        v-for="property in sortedProperties"
        :key="property.id"
        :property="property"
        @favorite-toggled="$emit('favorite-toggled', $event)"
      />
    </div>
  </div>
</template>

<script>
import PropertyCard from './PropertyCard.vue'

export default {
  name: 'PropertyListings',
  components: {
    PropertyCard
  },
  props: {
    properties: {
      type: Array,
      required: true
    },
    location: {
      type: String,
      default: 'Austin, TX'
    }
  },
  data() {
    return {
      sortBy: 'newest'
    }
  },
  computed: {
    sortedProperties() {
      const props = [...this.properties]
      
      switch(this.sortBy) {
        case 'price-low':
          return props.sort((a, b) => a.price - b.price)
        case 'price-high':
          return props.sort((a, b) => b.price - a.price)
        case 'beds':
          return props.sort((a, b) => b.beds - a.beds)
        case 'sqft':
          return props.sort((a, b) => {
            const aSqft = parseInt(a.sqft.replace(/,/g, ''))
            const bSqft = parseInt(b.sqft.replace(/,/g, ''))
            return bSqft - aSqft
          })
        case 'newest':
        default:
          return props.sort((a, b) => a.daysOnMarket - b.daysOnMarket)
      }
    }
  }
}
</script>

<style scoped>
.custom-scrollbar::-webkit-scrollbar {
  width: 6px;
}

.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.custom-scrollbar::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 3px;
}

.custom-scrollbar::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

select::-ms-expand {
  display: none;
}
</style>