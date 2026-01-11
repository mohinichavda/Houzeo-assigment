<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <Header />
    
    <!-- Filter Bar -->
    <FilterBar 
      @search="handleSearch"
      @filter-status="handleStatusFilter"
      @filter-price="handlePriceFilter"
      @filter-type="handleTypeFilter"
    />
    
    <!-- Main Content -->
    <div class="container mx-auto px-4 py-6">
      <div class="flex flex-col lg:flex-row gap-6">
        <!-- Map Section -->
        <MapSection :properties="filteredProperties" />
        
        <!-- Property Listings -->
        <PropertyListings :properties="filteredProperties" />
      </div>
    </div>
  </div>
</template>

<script>
import Header from './components/Header.vue'
import FilterBar from './components/FilterBar.vue'
import MapSection from './components/MapSection.vue'
import PropertyListings from './components/PropertyListings.vue'

export default {
  name: 'App',
  components: {
    Header,
    FilterBar,
    MapSection,
    PropertyListings
  },
  data() {
    return {
      searchQuery: '',
      statusFilter: '',
      priceFilter: '',
      typeFilter: '',
      properties: [
        {
          id: 1,
          images: [
            'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800',
            'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=800',
            'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=800',
            'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=800'
          ],
          type: 'House For Sale',
          status: 'For Sale',
          price: 875000,
          priceFormatted: '$875,000',
          beds: 4,
          baths: 3,
          sqft: '2,500',
          address: '123 Oak Street, San Francisco, CA 94102',
          city: 'San Francisco',
          state: 'CA',
          daysOnMarket: 6,
          coordinates: { lat: 37.7749, lng: -122.4194 }
        },
        {
          id: 2,
          images: [
            'https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?w=800',
            'https://images.unsplash.com/photo-1600047509807-ba8f99d2cdde?w=800',
            'https://images.unsplash.com/photo-1600585154526-990dced4db0d?w=800'
          ],
          type: 'Condo For Sale',
          status: 'For Sale',
          price: 1250000,
          priceFormatted: '$1,250,000',
          beds: 3,
          baths: 2,
          sqft: '1,800',
          address: '456 Pine Avenue, Los Angeles, CA 90028',
          city: 'Los Angeles',
          state: 'CA',
          daysOnMarket: 12,
          coordinates: { lat: 34.0522, lng: -118.2437 }
        },
        {
          id: 3,
          images: [
            'https://images.unsplash.com/photo-1600585154526-990dced4db0d?w=800',
            'https://images.unsplash.com/photo-1600607687644-c7171b42498f?w=800',
            'https://images.unsplash.com/photo-1600047509358-9dc75507daeb?w=800',
            'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800'
          ],
          type: 'House For Sale',
          status: 'For Sale',
          price: 650000,
          priceFormatted: '$650,000',
          beds: 3,
          baths: 2,
          sqft: '2,100',
          address: '789 Maple Drive, Austin, TX 78701',
          city: 'Austin',
          state: 'TX',
          daysOnMarket: 3,
          coordinates: { lat: 30.2672, lng: -97.7431 }
        },
        {
          id: 4,
          images: [
            'https://images.unsplash.com/photo-1600047509807-ba8f99d2cdde?w=800',
            'https://images.unsplash.com/photo-1600566753376-12c8ab7fb75b?w=800',
            'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?w=800'
          ],
          type: 'Townhouse For Sale',
          status: 'For Sale',
          price: 485000,
          priceFormatted: '$485,000',
          beds: 2,
          baths: 2,
          sqft: '1,450',
          address: '321 Elm Street, Seattle, WA 98101',
          city: 'Seattle',
          state: 'WA',
          daysOnMarket: 8,
          coordinates: { lat: 47.6062, lng: -122.3321 }
        },
        {
          id: 5,
          images: [
            'https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=800',
            'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?w=800'
          ],
          type: 'Villa For Sale',
          status: 'Sold',
          price: 2100000,
          priceFormatted: '$2,100,000',
          beds: 5,
          baths: 4,
          sqft: '3,800',
          address: '999 Beach Road, Miami, FL 33139',
          city: 'Miami',
          state: 'FL',
          daysOnMarket: 45,
          coordinates: { lat: 25.7617, lng: -80.1918 }
        },
        {
          id: 6,
          images: [
            'https://images.unsplash.com/photo-1600566753376-12c8ab7fb75b?w=800',
            'https://images.unsplash.com/photo-1600585154526-990dced4db0d?w=800',
            'https://images.unsplash.com/photo-1600607687644-c7171b42498f?w=800'
          ],
          type: 'Apartment For Sale',
          status: 'For Sale',
          price: 525000,
          priceFormatted: '$525,000',
          beds: 2,
          baths: 1,
          sqft: '1,200',
          address: '567 Broadway, New York, NY 10012',
          city: 'New York',
          state: 'NY',
          daysOnMarket: 15,
          coordinates: { lat: 40.7128, lng: -74.0060 }
        }
      ]
    }
  },
  computed: {
    filteredProperties() {
      let filtered = [...this.properties]
      
      // Search filter
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase()
        filtered = filtered.filter(property => {
          return (
            property.city.toLowerCase().includes(query) ||
            property.state.toLowerCase().includes(query) ||
            property.address.toLowerCase().includes(query) ||
            property.type.toLowerCase().includes(query)
          )
        })
      }
      
      // Status filter
      if (this.statusFilter) {
        filtered = filtered.filter(property => property.status === this.statusFilter)
      }
      
      // Price filter
      if (this.priceFilter) {
        filtered = filtered.filter(property => {
          if (this.priceFilter === '0-500000') {
            return property.price >= 0 && property.price <= 500000
          } else if (this.priceFilter === '500000-1000000') {
            return property.price > 500000 && property.price <= 1000000
          } else if (this.priceFilter === '1000000-2000000') {
            return property.price > 1000000 && property.price <= 2000000
          } else if (this.priceFilter === '2000000+') {
            return property.price > 2000000
          }
          return true
        })
      }
      
      // Type filter
      if (this.typeFilter) {
        filtered = filtered.filter(property => {
          return property.type.toLowerCase().includes(this.typeFilter.toLowerCase())
        })
      }
      
      return filtered
    }
  },
  methods: {
    handleSearch(query) {
      this.searchQuery = query
    },
    handleStatusFilter(status) {
      this.statusFilter = status
    },
    handlePriceFilter(price) {
      this.priceFilter = price
    },
    handleTypeFilter(type) {
      this.typeFilter = type
    }
  }
}
</script>

<style>
/* Global styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}
</style>