<script setup>
import Navigation from '@/Components/Navigation.vue';
import Footer from '@/Components/Footer.vue';
</script>

<template>
    <div class="min-h-screen bg-gray-50">
        <Navigation />
        <main>
            <slot />
        </main>
        <Footer />
    </div>
</template>
