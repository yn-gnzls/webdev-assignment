<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { ref } from 'vue';

const form = ref({
    name: '',
    email: '',
    subject: '',
    message: ''
});

const handleSubmit = () => {
    alert('Thank you for your message!');
    form.value = { name: '', email: '', subject: '', message: '' };
};
</script>

<template>
    <MainLayout>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <div class="text-center mb-12">
                <h1 class="text-4xl font-bold text-gray-900 mb-4">Contact Us</h1>
                <p class="text-xl text-gray-600">We would love to hear from you!</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <div class="bg-white rounded-lg shadow-md p-8">
                    <h2 class="text-2xl font-bold text-gray-900 mb-6">Send us a Message</h2>
                    <form @submit.prevent="handleSubmit" class="space-y-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Name</label>
                            <input v-model="form.name" type="text" required class="w-full px-4 py-2 border border-gray-300 rounded-lg" placeholder="Your name">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Email</label>
                            <input v-model="form.email" type="email" required class="w-full px-4 py-2 border border-gray-300 rounded-lg" placeholder="your@email.com">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Subject</label>
                            <input v-model="form.subject" type="text" required class="w-full px-4 py-2 border border-gray-300 rounded-lg" placeholder="Subject">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Message</label>
                            <textarea v-model="form.message" rows="5" required class="w-full px-4 py-2 border border-gray-300 rounded-lg" placeholder="Your message"></textarea>
                        </div>
                        <button type="submit" class="w-full bg-gradient-to-r from-red-500 to-orange-400 text-white py-3 rounded-lg font-semibold hover:opacity-90">
                            Send Message
                        </button>
                    </form>
                </div>

                <div>
                    <div class="bg-white rounded-lg shadow-md p-8 mb-6">
                        <h2 class="text-2xl font-bold text-gray-900 mb-6">Contact Information</h2>
                        <div class="space-y-4">
                            <div>
                                <h3 class="font-semibold text-gray-900 mb-1">Email</h3>
                                <p class="text-gray-600">info@cartlifee.com</p>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-900 mb-1">Phone</h3>
                                <p class="text-gray-600">+63 934 567 890</p>
                            </div>
                            <div>
                                <h3 class="font-semibold text-gray-900 mb-1">Address</h3>
                                <p class="text-gray-600">143 Malate Street, Manila City</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
