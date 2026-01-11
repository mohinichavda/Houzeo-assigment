<template>
  <header class="bg-white border-b border-gray-200 sticky top-0 z-50 shadow-sm">
    <div class="max-w-[1920px] mx-auto px-6">
      <div class="flex items-center justify-between h-14">
        <!-- Left: Navigation -->
        <nav class="hidden lg:flex items-center gap-5 text-[13px]">
          <a href="#" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Product</a>
          <button class="text-gray-700 hover:text-blue-600 transition-colors font-medium flex items-center gap-1">
            How Houzeo Works
            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <a href="#" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Reviews</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Buy</a>
          <button class="text-gray-700 hover:text-blue-600 transition-colors font-medium flex items-center gap-1">
            Sell
            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
          <a href="#" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Pricing</a>
          <button class="text-gray-700 hover:text-blue-600 transition-colors font-medium flex items-center gap-1">
            Resources
            <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
            </svg>
          </button>
        </nav>

        <!-- Center: Logo -->
        <div class="absolute left-1/2 transform -translate-x-1/2">
          <h1 class="text-xl font-bold tracking-wide">
            <span class="text-blue-600">Houzeo</span>
          </h1>
        </div>

        <!-- Right: Contact & Sign In -->
        <div class="hidden lg:flex items-center gap-5 text-[13px]">
          <div class="flex items-center gap-2 text-gray-700">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="font-semibold text-gray-900">(844) 448-0910</span>
            <span class="text-xs text-gray-500">(9am to 8pm CST, Mon-Sat)</span>
          </div>
          <div class="w-px h-4 bg-gray-300"></div>
          <a href="#" class="text-gray-700 hover:text-blue-600 transition-colors font-medium">Sign In</a>
        </div>

        <!-- Mobile: Hamburger Menu -->
        <button class="lg:hidden p-2">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: "Header"
};
</script>