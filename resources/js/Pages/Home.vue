<script setup>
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
  <Head title="Home" />
  <div class="min-h-screen bg-gradient-to-br from-slate-50 to-slate-100">
    <UserLayout>
        <!-- Home Page -->
        <div class="space-y-16 pb-16">
        <!-- Hero Section -->
        <section class="bg-gradient-to-r from-blue-600 to-blue-800 text-white py-20">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <h1 class="text-5xl font-bold mb-4">Welcome to Multitenant</h1>
            <p class="text-xl mb-8 text-blue-100">Discover amazing products at unbeatable prices</p>
            <button @click="currentPage = 'products'" class="bg-white text-blue-600 px-8 py-3 rounded-lg font-bold hover:bg-blue-50 transition">Shop Now</button>
            </div>
        </section>

        <!-- Featured Products -->
        <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <h2 class="text-3xl font-bold mb-8 text-gray-900">Featured Products</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="product in products.slice(0, 4)" :key="product.id" class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition">
                <div class="h-48 bg-gradient-to-br from-gray-200 to-gray-300 flex items-center justify-center">
                <span class="text-4xl">{{ product.icon }}</span>
                </div>
                <div class="p-4">
                <h3 class="font-bold text-gray-900 mb-2">{{ product.name }}</h3>
                <div class="flex items-center justify-between mb-4">
                    <span class="text-2xl font-bold text-blue-600">${{ product.price }}</span>
                    <span class="text-yellow-500">★ {{ product.rating }}</span>
                </div>
                <button @click="addToCart(product)" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition font-medium">Add to Cart</button>
                </div>
            </div>
            </div>
        </section>

        <!-- Stats Section -->
        <section class="bg-white py-12">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-center">
                <div>
                <div class="text-4xl font-bold text-blue-600 mb-2">10K+</div>
                <p class="text-gray-600">Happy Customers</p>
                </div>
                <div>
                <div class="text-4xl font-bold text-blue-600 mb-2">500+</div>
                <p class="text-gray-600">Products Available</p>
                </div>
                <div>
                <div class="text-4xl font-bold text-blue-600 mb-2">24/7</div>
                <p class="text-gray-600">Customer Support</p>
                </div>
            </div>
            </div>
        </section>
        </div>

        <!-- Cart Page -->
        <div v-if="currentPage === 'cart'" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <h1 class="text-4xl font-bold mb-8 text-gray-900">Shopping Cart</h1>
        
        <div v-if="cart.length === 0" class="bg-white rounded-lg shadow-md p-12 text-center">
            <div class="text-6xl mb-4">🛒</div>
            <h2 class="text-2xl font-bold text-gray-900 mb-4">Your cart is empty</h2>
            <p class="text-gray-600 mb-6">Start shopping to add items to your cart</p>
            <button @click="currentPage = 'products'" class="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-700 transition font-medium">Continue Shopping</button>
        </div>

        <div v-else class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            <!-- Cart Items -->
            <div class="lg:col-span-2">
            <div class="bg-white rounded-lg shadow-md overflow-hidden">
                <div class="divide-y">
                <div v-for="item in cart" :key="item.id" class="p-6 flex gap-4 hover:bg-gray-50 transition">
                    <div class="w-24 h-24 bg-gradient-to-br from-gray-200 to-gray-300 rounded-lg flex items-center justify-center flex-shrink-0">
                    <span class="text-3xl">{{ item.icon }}</span>
                    </div>
                    <div class="flex-1">
                    <h3 class="font-bold text-gray-900 mb-1">{{ item.name }}</h3>
                    <p class="text-gray-600 text-sm mb-3">{{ item.category }}</p>
                    <div class="flex items-center justify-between">
                        <span class="text-lg font-bold text-blue-600">${{ item.price }}</span>
                        <div class="flex items-center gap-2">
                        <button @click="decreaseQuantity(item.id)" class="bg-gray-200 text-gray-700 px-3 py-1 rounded hover:bg-gray-300 transition">-</button>
                        <span class="w-8 text-center font-bold">{{ item.quantity }}</span>
                        <button @click="increaseQuantity(item.id)" class="bg-gray-200 text-gray-700 px-3 py-1 rounded hover:bg-gray-300 transition">+</button>
                        </div>
                    </div>
                    </div>
                    <button @click="removeFromCart(item.id)" class="text-red-500 hover:text-red-700 transition font-medium">Remove</button>
                </div>
                </div>
            </div>
            </div>

            <!-- Order Summary -->
            <div class="lg:col-span-1">
            <div class="bg-white rounded-lg shadow-md p-6 sticky top-24">
                <h2 class="text-xl font-bold text-gray-900 mb-6">Order Summary</h2>
                
                <div class="space-y-3 mb-6 pb-6 border-b">
                <div class="flex justify-between text-gray-600">
                    <span>Subtotal</span>
                    <span>${{ subtotal.toFixed(2) }}</span>
                </div>
                <div class="flex justify-between text-gray-600">
                    <span>Shipping</span>
                    <span>${{ shipping.toFixed(2) }}</span>
                </div>
                <div class="flex justify-between text-gray-600">
                    <span>Tax</span>
                    <span>${{ tax.toFixed(2) }}</span>
                </div>
                </div>

                <div class="flex justify-between items-center mb-6">
                <span class="text-lg font-bold text-gray-900">Total</span>
                <span class="text-2xl font-bold text-blue-600">${{ total.toFixed(2) }}</span>
                </div>

                <button class="w-full bg-blue-600 text-white py-3 rounded-lg hover:bg-blue-700 transition font-bold mb-3">Proceed to Checkout</button>
                <button @click="currentPage = 'products'" class="w-full border border-gray-300 text-gray-700 py-3 rounded-lg hover:bg-gray-50 transition font-medium">Continue Shopping</button>
            </div>
            </div>
        </div>
        </div>
    </UserLayout>

  </div>
</template>