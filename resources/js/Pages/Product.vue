<script setup>
import { ref, computed } from 'vue'
import { Head } from '@inertiajs/vue3'
import UserLayout from '../Layouts/UserLayout.vue'

const currentPage = ref('home')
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
<UserLayout>
<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <h1 class="text-4xl font-bold mb-8 text-gray-900">Our Products</h1>
    
    <div class="grid grid-cols-1 lg:grid-cols-4 gap-8">
    <!-- Sidebar Filters -->
    <div class="lg:col-span-1">
        <div class="bg-white p-6 rounded-lg shadow-md">
        <h3 class="font-bold text-lg mb-4 text-gray-900">Filters</h3>
        
        <div class="mb-6">
            <label class="block text-sm font-medium text-gray-700 mb-2">Category</label>
            <select v-model="selectedCategory" class="w-full border border-gray-300 rounded-lg px-3 py-2">
            <option value="">All Categories</option>
            <option value="Electronics">Electronics</option>
            <option value="Fashion">Fashion</option>
            <option value="Home">Home</option>
            </select>
        </div>

        <div class="mb-6">
            <label class="block text-sm font-medium text-gray-700 mb-2">Sort By</label>
            <select v-model="sortBy" class="w-full border border-gray-300 rounded-lg px-3 py-2">
            <option value="name">Name</option>
            <option value="price">Price: Low to High</option>
            <option value="price-desc">Price: High to Low</option>
            <option value="rating">Rating</option>
            </select>
        </div>

        <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Search</label>
            <input v-model="searchQuery" type="text" placeholder="Search products..." class="w-full border border-gray-300 rounded-lg px-3 py-2">
        </div>
        </div>
    </div>

    <!-- Products Grid -->
    <div class="lg:col-span-3">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div v-for="product in filteredAndSortedProducts" :key="product.id" class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition">
            <div class="h-48 bg-gradient-to-br from-gray-200 to-gray-300 flex items-center justify-center">
            <span class="text-5xl">{{ product.icon }}</span>
            </div>
            <div class="p-4">
            <h3 class="font-bold text-gray-900 mb-2">{{ product.name }}</h3>
            <p class="text-sm text-gray-600 mb-3">{{ product.category }}</p>
            <div class="flex items-center justify-between mb-4">
                <span class="text-2xl font-bold text-blue-600">${{ product.price }}</span>
                <span class="text-yellow-500">★ {{ product.rating }}</span>
            </div>
            <button @click="addToCart(product)" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition font-medium">Add to Cart</button>
            </div>
        </div>
        </div>
    </div>
    </div>
</div>
</UserLayout>
</template>