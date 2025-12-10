<script setup>
import { Link } from '@inertiajs/vue3';

const navigation = [
    { name: 'Home', href: '/' },
    { name: 'Products', href: '/products' },
    { name: 'About Us', href: '/about' },
    { name: 'Contact Us', href: '/contact' },
];
</script>

<template>
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <Link href="/" class="text-2xl font-bold text-red-500">
                        Cartlifee
                    </Link>
                </div>

                <div class="hidden md:flex items-center space-x-8">
                    <Link
                        v-for="item in navigation"
                        :key="item.name"
                        :href="item.href"
                        class="text-gray-700 hover:text-red-500 px-3 py-2 text-sm font-medium transition-colors"
                    >
                        {{ item.name }}
                    </Link>
                    <button class="bg-gradient-to-r from-red-500 to-orange-400 text-white px-4 py-2 rounded-lg hover:opacity-90 transition-all">
                        Cart (0)
                    </button>
                </div>
            </div>
        </div>
    </nav>
</template>
