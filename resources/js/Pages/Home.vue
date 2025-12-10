<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import MainLayout from '@/Layouts/MainLayout.vue';
import { Link } from '@inertiajs/vue3';

// Hero carousel images

const heroImages = [
    'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=1600&auto=format&fit=crop&q=80',
    'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=1600&auto=format&fit=crop&q=80',
    'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=1600&auto=format&fit=crop&q=80',
];

const currentHeroIndex = ref(0);

function prevHero() {
    currentHeroIndex.value = (currentHeroIndex.value - 1 + heroImages.length) % heroImages.length;
}

function nextHero() {
    currentHeroIndex.value = (currentHeroIndex.value + 1) % heroImages.length;
}

// Autoplay and pause on hover

const isPaused = ref(false);
const autoplayInterval = 5000; // ms
let autoplayTimer = null;

function startAutoplay() {
    stopAutoplay();
    autoplayTimer = setInterval(() => {
        if (!isPaused.value) nextHero();
    }, autoplayInterval);
}

function stopAutoplay() {
    if (autoplayTimer) {
        clearInterval(autoplayTimer);
        autoplayTimer = null;
    }
}

function goToHero(i) {
    currentHeroIndex.value = i % heroImages.length;
}

function onKeydown(e) {
    if (e.key === 'ArrowLeft') prevHero();
    if (e.key === 'ArrowRight') nextHero();
}

onMounted(() => {
    startAutoplay();
    window.addEventListener('keydown', onKeydown);
});

onUnmounted(() => {
    stopAutoplay();
    window.removeEventListener('keydown', onKeydown);
});

const featuredProducts = [
    { id: 1, name: 'Wireless Headphones', price: 999, image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500' },
    { id: 2, name: 'Smart Watch', price: 2999, image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500' },
    { id: 3, name: 'Laptop Stand', price: 499, image: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=500' },
    { id: 4, name: 'Keyboard', price: 799, image: 'https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=500' },
];
</script>

<template>
    <MainLayout>

        <!-- Hero Section: image carousel with side arrows -->

        <div class="relative">
            <div
                class="h-96 sm:h-[28rem] bg-cover bg-center flex items-center text-white"
                :style="{ backgroundImage: `url(${heroImages[currentHeroIndex]})` }"
                @mouseenter="isPaused = true"
                @mouseleave="isPaused = false"
            >
                <!-- Overlay Gradient -->

                <div class="absolute inset-0 bg-gradient-to-r from-red-500/80 to-orange-400/60"></div>

                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 relative z-10 text-center">
                    <h1 class="text-5xl font-bold mb-6">Welcome to Cartlifee</h1>
                    <p class="text-xl mb-8">Discover amazing products at unbeatable prices</p>
                    <Link href="/products" class="px-8 py-3 rounded-lg font-semibold inline-block bg-gradient-to-r from-red-500 to-orange-400 text-white hover:opacity-90 transition-all">
                        Shop Now
                    </Link>
                </div>

                <!-- Left arrow -->

                <button
                    @click="prevHero"
                    aria-label="Previous image"
                    class="absolute left-4 top-1/2 transform -translate-y-1/2 z-20 bg-white/30 hover:bg-white/50 text-white rounded-full w-12 h-12 flex items-center justify-center"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
                    </svg>
                </button>

                <!-- Right arrow -->

                <button
                    @click="nextHero"
                    aria-label="Next image"
                    class="absolute right-4 top-1/2 transform -translate-y-1/2 z-20 bg-white/30 hover:bg-white/50 text-white rounded-full w-12 h-12 flex items-center justify-center"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
                    </svg>
                </button>

                <!-- Dots / indicators -->

                <div class="absolute bottom-6 left-1/2 transform -translate-x-1/2 z-30">
                    <ul class="flex gap-2">
                        <li v-for="(img, idx) in heroImages" :key="idx">
                            <button
                                @click="goToHero(idx)"
                                :aria-label="`Go to slide ${idx + 1}`"
                                :class="{
                                    'w-3 h-3 rounded-full bg-white/90 ring-2 ring-white': true,
                                    'opacity-100': currentHeroIndex === idx,
                                    'opacity-50': currentHeroIndex !== idx
                                }"
                            ></button>
                        </li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Featured Products -->

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
            <h2 class="text-3xl font-bold text-gray-900 mb-8">Featured Products</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div v-for="product in featuredProducts" :key="product.id" class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-xl transition-shadow">
                    <img :src="product.image" :alt="product.name" class="w-full h-64 object-cover">
                    <div class="p-4">
                        <h3 class="text-lg font-semibold text-gray-900 mb-2">{{ product.name }}</h3>
                        <p class="bg-clip-text text-transparent bg-gradient-to-r from-red-500 to-orange-400 font-bold text-xl mb-4">₱{{ product.price }}</p>
                        <button class="w-full bg-gradient-to-r from-red-500 to-orange-400 text-white py-2 rounded-lg hover:opacity-90 transition-all">
                            Add to Cart
                        </button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Features Section -->

        <div class="bg-white py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="text-center">
                            <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                                <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Free Shipping</h3>
                        <p class="text-gray-600">On orders over ₱500</p>
                    </div>
                    <div class="text-center">
                            <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                                <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">24/7 Support</h3>
                        <p class="text-gray-600">Always here to help</p>
                    </div>
                    <div class="text-center">
                            <div class="bg-red-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
                                <svg class="w-8 h-8 text-red-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-semibold mb-2">Secure Payment</h3>
                        <p class="text-gray-600">100% protected transactions</p>
                    </div>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
