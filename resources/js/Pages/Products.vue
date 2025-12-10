<script setup>
import MainLayout from '@/Layouts/MainLayout.vue';
import { ref } from 'vue';

const categories = ['All', 'Electronics', 'Accessories', 'Clothing', 'Home'];
const selectedCategory = ref('All');

const products = [
    { id: 1, name: 'Wireless Headphones', price: 999, category: 'Electronics', image: 'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500' },
    { id: 2, name: 'Smart Watch', price: 2999, category: 'Electronics', image: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500' },
    { id: 3, name: 'Laptop Stand', price: 499, category: 'Accessories', image: 'https://images.unsplash.com/photo-1527864550417-7fd91fc51a46?w=500' },
    { id: 4, name: 'Mechanical Keyboard', price: 799, category: 'Electronics', image: 'https://images.unsplash.com/photo-1587829741301-dc798b83add3?w=500' },
    { id: 5, name: 'Wireless Mouse', price: 299, category: 'Electronics', image: 'https://images.unsplash.com/photo-1527814050087-3793815479db?w=500' },
    { id: 6, name: 'Phone Case', price: 199, category: 'Accessories', image: 'https://images.unsplash.com/photo-1601784551446-20c9e07cdbdb?w=500' },
    { id: 7, name: 'T-Shirt', price: 249, category: 'Clothing', image: 'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500' },
    { id: 8, name: 'Coffee Mug', price: 129, category: 'Home', image: 'https://images.unsplash.com/photo-1514228742587-6b1558fcca3d?w=500' },
];

const filteredProducts = ref(products);

const filterByCategory = (category) => {
    selectedCategory.value = category;
    if (category === 'All') {
        filteredProducts.value = products;
    } else {
        filteredProducts.value = products.filter(p => p.category === category);
    }
};
</script>

<template>
    <MainLayout>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
            <h1 class="text-4xl font-bold text-gray-900 mb-8">Our Products</h1>

            <!-- Category Filter -->
            <div class="mb-8 flex flex-wrap gap-4">
                <button
                    v-for="category in categories"
                    :key="category"
                    @click="filterByCategory(category)"
                    :class="[
                        'px-6 py-2 rounded-lg font-medium transition-colors',
                        selectedCategory === category
                            ? 'bg-gradient-to-r from-red-500 to-orange-400 text-white'
                            : 'bg-white text-gray-700 hover:bg-gray-100'
                    ]"
                >
                    {{ category }}
                </button>
            </div>

            <!-- Products Grid -->
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div v-for="product in filteredProducts" :key="product.id" class="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-xl transition-shadow">
                    <img :src="product.image" :alt="product.name" class="w-full h-64 object-cover">
                    <div class="p-4">
                        <span class="text-xs text-gray-500 uppercase">{{ product.category }}</span>
                        <h3 class="text-lg font-semibold text-gray-900 mb-2">{{ product.name }}</h3>
                        <p class="bg-clip-text text-transparent bg-gradient-to-r from-red-500 to-orange-400 font-bold text-xl mb-4">₱{{ product.price }}</p>
                        <button class="w-full bg-gradient-to-r from-red-500 to-orange-400 text-white py-2 rounded-lg hover:opacity-90 transition-all">
                            Add to Cart
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </MainLayout>
</template>
