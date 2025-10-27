<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import { Link } from '@inertiajs/vue3';
import { ref, computed } from 'vue'
import { Head } from '@inertiajs/vue3'
import UserLayout from '../Layouts/UserLayout.vue'

const currentPage = ref('/')
const cart = ref([])
const selectedCategory = ref('')
const sortBy = ref('name')
const searchQuery = ref('')
const contactForm = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})

const products = ref([
  { id: 1, name: 'Wireless Headphones', price: 79.99, rating: 4.5, category: 'Electronics', icon: '🎧' },
  { id: 2, name: 'Smart Watch', price: 199.99, rating: 4.8, category: 'Electronics', icon: '⌚' },
  { id: 3, name: 'Laptop Backpack', price: 49.99, rating: 4.3, category: 'Fashion', icon: '🎒' },
  { id: 4, name: 'USB-C Cable', price: 12.99, rating: 4.6, category: 'Electronics', icon: '🔌' },
  { id: 5, name: 'Desk Lamp', price: 34.99, rating: 4.4, category: 'Home', icon: '💡' },
  { id: 6, name: 'Coffee Maker', price: 89.99, rating: 4.7, category: 'Home', icon: '☕' },
  { id: 7, name: 'Running Shoes', price: 119.99, rating: 4.5, category: 'Fashion', icon: '👟' },
  { id: 8, name: 'Phone Stand', price: 19.99, rating: 4.2, category: 'Electronics', icon: '📱' },
  { id: 9, name: 'Yoga Mat', price: 29.99, rating: 4.6, category: 'Home', icon: '🧘' },
  { id: 10, name: 'Sunglasses', price: 99.99, rating: 4.4, category: 'Fashion', icon: '😎' },
  { id: 11, name: 'Portable Speaker', price: 59.99, rating: 4.5, category: 'Electronics', icon: '🔊' },
  { id: 12, name: 'Plant Pot', price: 24.99, rating: 4.3, category: 'Home', icon: '🪴' }
])

const filteredAndSortedProducts = computed(() => {
  let filtered = products.value.filter(product => {
    const matchCategory = !selectedCategory.value || product.category === selectedCategory.value
    const matchSearch = !searchQuery.value || product.name.toLowerCase().includes(searchQuery.value.toLowerCase())
    return matchCategory && matchSearch
  })

  if (sortBy.value === 'price') {
    filtered.sort((a, b) => a.price - b.price)
  } else if (sortBy.value === 'price-desc') {
    filtered.sort((a, b) => b.price - a.price)
  } else if (sortBy.value === 'rating') {
    filtered.sort((a, b) => b.rating - a.rating)
  } else {
    filtered.sort((a, b) => a.name.localeCompare(b.name))
  }

  return filtered
})

const subtotal = computed(() => {
  return cart.value.reduce((sum, item) => sum + (item.price * item.quantity), 0)
})

const shipping = computed(() => {
  return subtotal.value > 100 ? 0 : 9.99
})

const tax = computed(() => {
  return subtotal.value * 0.08
})

const total = computed(() => {
  return subtotal.value + shipping.value + tax.value
})

const addToCart = (product) => {
  const existingItem = cart.value.find(item => item.id === product.id)
  if (existingItem) {
    existingItem.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
}

const removeFromCart = (productId) => {
  cart.value = cart.value.filter(item => item.id !== productId)
}

const increaseQuantity = (productId) => {
  const item = cart.value.find(item => item.id === productId)
  if (item) item.quantity++
}

const decreaseQuantity = (productId) => {
  const item = cart.value.find(item => item.id === productId)
  if (item && item.quantity > 1) item.quantity--
}

const submitContact = () => {
  alert(`Thank you ${contactForm.value.name}! We'll get back to you soon.`)
  contactForm.value = { name: '', email: '', subject: '', message: '' }
}
</script>

<template>
<!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="flex items-center gap-2 cursor-pointer" @click="currentPage = '/'">
            <div class="w-8 h-8 bg-blue-600 rounded-lg flex items-center justify-center">
              <span class="text-white font-bold">S</span>
            </div>
            <span class="font-bold text-xl text-gray-900">Multitenant</span>
          </div>
          
          <div class="hidden md:flex gap-8">
            <Link
                :href="route('/')"
                :class="['font-medium transition', $page.url === '/' ? 'text-blue-600' : 'text-gray-600 hover:text-blue-600']"
            >
                Home
            </Link>

            <Link
                :href="route('products')"
                :class="['font-medium transition', $page.url.startsWith('/product') ? 'text-blue-600' : 'text-gray-600 hover:text-blue-600']"
            >
                Products
            </Link>

            <Link
                :href="route('about')"
                :class="['font-medium transition', $page.url.startsWith('/about') ? 'text-blue-600' : 'text-gray-600 hover:text-blue-600']"
            >
                About
            </Link>

            
          </div>

          <div class="flex items-center gap-4">
            <button @click="currentPage = 'cart'" class="relative">
              <svg class="w-6 h-6 text-gray-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path>
              </svg>
              <span v-if="cart.length > 0" class="absolute -top-2 -right-2 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center font-bold">{{ cart.length }}</span>
            </button>
          </div>
        </div>
      </div>
    </nav>

    <main class="flex-1">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12 mt-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div>
            <h3 class="font-bold mb-4">About</h3>
            <ul class="space-y-2 text-gray-400">
              <li><button @click="currentPage = 'about'" class="hover:text-white transition">About Us</button></li>
              <li><a href="#" class="hover:text-white transition">Careers</a></li>
              <li><a href="#" class="hover:text-white transition">Blog</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Support</h3>
            <ul class="space-y-2 text-gray-400">
              <li><button @click="currentPage = 'contact'" class="hover:text-white transition">Contact Us</button></li>
              <li><a href="#" class="hover:text-white transition">FAQ</a></li>
              <li><a href="#" class="hover:text-white transition">Shipping Info</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Legal</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-white transition">Privacy Policy</a></li>
              <li><a href="#" class="hover:text-white transition">Terms of Service</a></li>
              <li><a href="#" class="hover:text-white transition">Returns</a></li>
            </ul>
          </div>
          <div>
            <h3 class="font-bold mb-4">Follow Us</h3>
            <ul class="space-y-2 text-gray-400">
              <li><a href="#" class="hover:text-white transition">Facebook</a></li>
              <li><a href="#" class="hover:text-white transition">Twitter</a></li>
              <li><a href="#" class="hover:text-white transition">Instagram</a></li>
            </ul>
          </div>
        </div>
        <div class="border-t border-gray-800 pt-8 text-center text-gray-400">
          <p>&copy; 2025 ShopHub. All rights reserved.</p>
        </div>
      </div>
    </footer>
</template>