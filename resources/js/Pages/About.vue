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
    <h1 class="text-4xl font-bold mb-8 text-gray-900">About ShopHub</h1>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12 mb-12">
    <div>
        <h2 class="text-2xl font-bold mb-4 text-gray-900">Our Story</h2>
        <p class="text-gray-600 mb-4">ShopHub was founded in 2020 with a mission to make online shopping accessible, affordable, and enjoyable for everyone. We believe in providing quality products at competitive prices.</p>
        <p class="text-gray-600">Our team is dedicated to delivering exceptional customer service and ensuring every shopping experience is memorable.</p>
    </div>
    <div class="bg-gradient-to-br from-blue-100 to-blue-200 rounded-lg p-8 flex items-center justify-center">
        <span class="text-6xl">🛍️</span>
    </div>
    </div>

    <div class="bg-white rounded-lg shadow-md p-8 mb-12">
    <h2 class="text-2xl font-bold mb-6 text-gray-900">Why Choose Us?</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div>
        <div class="text-4xl mb-3">✓</div>
        <h3 class="font-bold text-lg mb-2 text-gray-900">Quality Products</h3>
        <p class="text-gray-600">We carefully curate our product selection to ensure the highest quality.</p>
        </div>
        <div>
        <div class="text-4xl mb-3">✓</div>
        <h3 class="font-bold text-lg mb-2 text-gray-900">Best Prices</h3>
        <p class="text-gray-600">Competitive pricing without compromising on quality or service.</p>
        </div>
        <div>
        <div class="text-4xl mb-3">✓</div>
        <h3 class="font-bold text-lg mb-2 text-gray-900">Fast Shipping</h3>
        <p class="text-gray-600">Quick and reliable delivery to your doorstep.</p>
        </div>
    </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-4 gap-6">
    <div class="bg-blue-50 rounded-lg p-6 text-center">
        <div class="text-3xl font-bold text-blue-600 mb-2">10K+</div>
        <p class="text-gray-600">Happy Customers</p>
    </div>
    <div class="bg-blue-50 rounded-lg p-6 text-center">
        <div class="text-3xl font-bold text-blue-600 mb-2">500+</div>
        <p class="text-gray-600">Products</p>
    </div>
    <div class="bg-blue-50 rounded-lg p-6 text-center">
        <div class="text-3xl font-bold text-blue-600 mb-2">50+</div>
        <p class="text-gray-600">Brands</p>
    </div>
    <div class="bg-blue-50 rounded-lg p-6 text-center">
        <div class="text-3xl font-bold text-blue-600 mb-2">24/7</div>
        <p class="text-gray-600">Support</p>
    </div>
    </div>
</div>
</UserLayout>
</template>
