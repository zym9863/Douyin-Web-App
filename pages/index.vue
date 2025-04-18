<template>
  <section class="relative text-center py-24 bg-gradient-to-r from-[#FE2C55] to-[#25F4EE] text-white overflow-hidden">
    <h1 class="relative text-5xl md:text-7xl font-extrabold mb-4 drop-shadow-lg">欢迎来到抖音</h1>
    <p class="text-lg md:text-2xl mb-8">捕捉美好瞬间，分享创意短视频</p>
    <NuxtLink to="/features" class="inline-block px-8 py-4 bg-black text-white font-semibold rounded-full shadow-lg hover:bg-gray-900 transition">探索功能</NuxtLink>
  </section>
  <section class="py-16 bg-gray-50">
    <div class="container mx-auto grid md:grid-cols-3 gap-8">
      <div class="group text-center p-8 bg-white rounded-2xl shadow-md hover:shadow-xl transform hover:scale-105 transition duration-300">
        <div class="mx-auto w-12 h-12 bg-indigo-100 text-indigo-600 flex items-center justify-center rounded-full mb-4 text-2xl">🎵</div>
        <h3 class="text-xl font-semibold mb-2">热门音乐</h3>
        <p class="text-gray-600">内置海量音乐库，随心配合视频。</p>
      </div>
      <div class="group text-center p-8 bg-white rounded-2xl shadow-md hover:shadow-xl transform hover:scale-105 transition duration-300">
        <div class="mx-auto w-12 h-12 bg-indigo-100 text-indigo-600 flex items-center justify-center rounded-full mb-4 text-2xl">🎨</div>
        <h3 class="text-xl font-semibold mb-2">多彩滤镜</h3>
        <p class="text-gray-600">丰富滤镜，轻松打造大片感。</p>
      </div>
      <div class="group text-center p-8 bg-white rounded-2xl shadow-md hover:shadow-xl transform hover:scale-105 transition duration-300">
        <div class="mx-auto w-12 h-12 bg-indigo-100 text-indigo-600 flex items-center justify-center rounded-full mb-4 text-2xl">🚀</div>
        <h3 class="text-xl font-semibold mb-2">全球社区</h3>
        <p class="text-gray-600">与世界分享你的创意。</p>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>
