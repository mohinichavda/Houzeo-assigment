<template>
  <div class="bg-white border-b border-gray-200 sticky top-16 z-40">
    <div class="container mx-auto px-4 py-3">
      <div class="flex flex-wrap items-center gap-3">
        <!-- Location Search Input with Search Icon -->
        <div class="relative">
          <input
            v-model="locationSearch"
            type="text"
            placeholder="Austin, TX"
            class="w-36 h-9 pl-3 pr-8 text-sm border border-gray-300 rounded focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300"
            @input="$emit('search', locationSearch)"
          />
          <button 
            v-if="locationSearch"
            @click="clearLocation"
            class="absolute right-8 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600"
          >
            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
            </svg>
          </button>
          <button class="absolute right-2 top-1/2 -translate-y-1/2 bg-blue-600 text-white rounded-full p-1">
            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
            </svg>
          </button>
        </div>

        <!-- For Sale Dropdown -->
        <div class="relative">
          <select 
            v-model="status"
            @change="$emit('filter-status', status)"
            class="w-28 h-9 pl-3 pr-8 text-sm border border-gray-300 rounded appearance-none bg-white focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300 cursor-pointer"
          >
            <option value="">For Sale</option>
            <option value="For Sale">For Sale</option>
            <option value="Sold">Sold</option>
          </select>
          <svg class="w-4 h-4 absolute right-2 top-1/2 -translate-y-1/2 pointer-events-none text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
          </svg>
        </div>

        <!-- Price Dropdown -->
        <div class="relative">
          <select 
            v-model="price"
            @change="$emit('filter-price', price)"
            class="w-24 h-9 pl-3 pr-8 text-sm border border-gray-300 rounded appearance-none bg-white focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300 cursor-pointer"
          >
            <option value="">Price</option>
            <option value="0-500000">$0 - $500k</option>
            <option value="500000-1000000">$500k - $1M</option>
            <option value="1000000-2000000">$1M - $2M</option>
            <option value="2000000+">$2M+</option>
          </select>
          <svg class="w-4 h-4 absolute right-2 top-1/2 -translate-y-1/2 pointer-events-none text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
          </svg>
        </div>

        <!-- Beds & Baths Dropdown -->
        <div class="relative">
          <select 
            class="w-32 h-9 pl-3 pr-8 text-sm border border-gray-300 rounded appearance-none bg-white focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300 cursor-pointer"
          >
            <option value="">Beds & Baths</option>
            <option value="1">1+ Beds</option>
            <option value="2">2+ Beds</option>
            <option value="3">3+ Beds</option>
            <option value="4">4+ Beds</option>
          </select>
          <svg class="w-4 h-4 absolute right-2 top-1/2 -translate-y-1/2 pointer-events-none text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
          </svg>
        </div>

        <!-- Property Type Dropdown -->
        <div class="relative">
          <select 
            v-model="propertyType"
            @change="$emit('filter-type', propertyType)"
            class="w-36 h-9 pl-3 pr-8 text-sm border border-gray-300 rounded appearance-none bg-white focus:outline-none focus:border-blue-500 hover:border-blue-400 transition-colors duration-300 cursor-pointer"
          >
            <option value="">Property Type</option>
            <option value="House">House</option>
            <option value="Condo">Condo</option>
            <option value="Townhouse">Townhouse</option>
            <option value="Apartment">Apartment</option>
            <option value="Multi family">Multi Family</option>
          </select>
          <svg class="w-4 h-4 absolute right-2 top-1/2 -translate-y-1/2 pointer-events-none text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
          </svg>
        </div>

        <!-- Filters Button -->
        <button 
          class="h-9 px-4 text-sm border border-gray-300 rounded bg-white hover:border-blue-400 transition-colors duration-300 flex items-center gap-2 font-medium"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"/>
          </svg>
          Filters
        </button>

        <!-- Saved Button -->
        <button 
          class="h-9 px-4 text-sm border border-gray-300 rounded bg-white hover:border-blue-400 transition-colors duration-300 flex items-center gap-2 font-medium"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 5a2 2 0 012-2h10a2 2 0 012 2v16l-7-3.5L5 21V5z"/>
          </svg>
          Saved
        </button>

        <!-- Start Free Listing Button (Right aligned) -->
        <div class="ml-auto">
          <button 
            class="h-9 px-5 text-sm bg-blue-600 text-white rounded hover:bg-blue-700 transition-colors duration-300 font-medium"
          >
            Start Free Listing
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FilterBar',
  data() {
    return {
      locationSearch: 'Austin, TX',
      status: '',
      price: '',
      propertyType: ''
    }
  },
  methods: {
    clearLocation() {
      this.locationSearch = ''
      this.$emit('search', '')
    }
  }
}
</script>

<style scoped>
/* Remove default select arrow in IE */
select::-ms-expand {
  display: none;
}
</style>