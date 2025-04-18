<template>
  <div class="min-h-screen flex flex-col">
    <header class="bg-white shadow">
      <div class="container mx-auto px-4 py-4 flex justify-between items-center">
        <a href="/" class="text-2xl font-bold text-indigo-600">抖音</a>
        <nav>
          <ul class="flex space-x-4">
            <li><NuxtLink to="/" class="text-gray-700 hover:text-indigo-600">首页</NuxtLink></li>
            <li><NuxtLink to="/features" class="text-gray-700 hover:text-indigo-600">功能</NuxtLink></li>
            <li><NuxtLink to="/about" class="text-gray-700 hover:text-indigo-600">关于我们</NuxtLink></li>
            <li><NuxtLink to="/contact" class="text-gray-700 hover:text-indigo-600">联系我们</NuxtLink></li>
          </ul>
        </nav>
      </div>
    </header>
    <main class="flex-grow container mx-auto px-4 py-8">
      <slot />
    </main>
    <footer class="bg-gray-800">
      <div class="container mx-auto px-4 py-6 text-center text-gray-400">
        &copy; 2025 抖音. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<script setup>
// Layout script (if needed)
</script>
