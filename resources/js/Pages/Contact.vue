
<template>
    <!-- Contact Page -->
    <divclass="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <h1 class="text-4xl font-bold mb-8 text-gray-900">Contact Us</h1>
    
    <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
        <!-- Contact Form -->
        <div class="bg-white rounded-lg shadow-md p-8">
        <h2 class="text-2xl font-bold mb-6 text-gray-900">Send us a Message</h2>
        <form @submit.prevent="submitContact" class="space-y-4">
            <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Name</label>
            <input v-model="contactForm.name" type="text" class="w-full border border-gray-300 rounded-lg px-4 py-2" required>
            </div>
            <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Email</label>
            <input v-model="contactForm.email" type="email" class="w-full border border-gray-300 rounded-lg px-4 py-2" required>
            </div>
            <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Subject</label>
            <input v-model="contactForm.subject" type="text" class="w-full border border-gray-300 rounded-lg px-4 py-2" required>
            </div>
            <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Message</label>
            <textarea v-model="contactForm.message" rows="5" class="w-full border border-gray-300 rounded-lg px-4 py-2" required></textarea>
            </div>
            <button type="submit" class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition font-medium">Send Message</button>
        </form>
        </div>

        <!-- Contact Information -->
        <div class="space-y-6">
        <div class="bg-white rounded-lg shadow-md p-6">
            <h3 class="font-bold text-lg mb-2 text-gray-900">Email</h3>
            <p class="text-gray-600">support@shophub.com</p>
        </div>
        <div class="bg-white rounded-lg shadow-md p-6">
            <h3 class="font-bold text-lg mb-2 text-gray-900">Phone</h3>
            <p class="text-gray-600">+1 (555) 123-4567</p>
        </div>
        <div class="bg-white rounded-lg shadow-md p-6">
            <h3 class="font-bold text-lg mb-2 text-gray-900">Address</h3>
            <p class="text-gray-600">123 Shopping Street<br>Commerce City, CC 12345<br>United States</p>
        </div>
        <div class="bg-white rounded-lg shadow-md p-6">
            <h3 class="font-bold text-lg mb-2 text-gray-900">Business Hours</h3>
            <p class="text-gray-600">Monday - Friday: 9:00 AM - 6:00 PM<br>Saturday: 10:00 AM - 4:00 PM<br>Sunday: Closed</p>
        </div>
        </div>
    </div>
    </div>
</template>