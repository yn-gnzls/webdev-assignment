<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
</script>

<template>
    <MainLayout>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <!-- Header -->
            <div class="text-center mb-16">
                <h1 class="text-4xl font-bold text-gray-900 mb-4">About Cartlifee</h1>
                <p class="text-xl text-gray-600 max-w-3xl mx-auto">
                    We're on a mission to revolutionize online shopping by providing quality products,
                    exceptional service, and an amazing customer experience.
                </p>
            </div>

            <!-- Story Section -->
            <div class="bg-white rounded-lg shadow-md p-8 mb-16">
                <h2 class="text-3xl font-bold text-gray-900 mb-6">Our Story</h2>
                <div class="prose prose-lg max-w-none text-gray-600">
                    <p class="mb-4">
                        Founded in 2025, Cartlifee started with a simple idea: make online shopping easy,
                        enjoyable, and accessible to everyone. What began as a small startup has grown
                        into a thriving e-commerce platform serving thousands of satisfied customers.
                    </p>
                    <p class="mb-4">
                        We carefully curate our product selection to ensure that every item meets our
                        high standards for quality and value. Our team works tirelessly to bring you
                        the latest trends and timeless classics at competitive prices.
                    </p>
                    <p>
                        Today, we're proud to be one of the fastest-growing online retailers, and we're
                        just getting started. Thank you for being part of our journey!
                    </p>
                </div>
            </div>

            <!-- Values Section -->
            <div class="mb-16">
                <h2 class="text-3xl font-bold text-gray-900 mb-8 text-center">Our Values</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="bg-white rounded-lg shadow-md p-6 text-center">
                        <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-3">Quality First</h3>
                        <p class="text-gray-600">We never compromise on product quality and customer satisfaction.</p>
                    </div>
                    <div class="bg-white rounded-lg shadow-md p-6 text-center">
                        <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-3">Customer Focused</h3>
                        <p class="text-gray-600">Your happiness is our priority. We're here to serve you better.</p>
                    </div>
                    <div class="bg-white rounded-lg shadow-md p-6 text-center">
                        <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                            <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-3">Innovation</h3>
                        <p class="text-gray-600">We constantly evolve to bring you the best shopping experience.</p>
                    </div>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
