<template>
  <section class="relative text-center py-24 bg-gradient-to-r from-[#FE2C55] to-[#25F4EE] text-white overflow-hidden">
    <NuxtLink to="/" class="absolute top-4 left-4 inline-block px-4 py-2 bg-white text-[#FE2C55] font-semibold rounded-full shadow-lg hover:bg-gray-100 transition">返回首页</NuxtLink>
    <div class="absolute top-0 left-0 w-40 h-40 bg-white opacity-10 rounded-full -translate-x-1/2 -translate-y-1/2"></div>
    <div class="absolute bottom-0 right-0 w-56 h-56 bg-white opacity-10 rounded-full translate-x-1/2 translate-y-1/2"></div>
    <h1 class="text-5xl md:text-6xl font-extrabold mb-6 drop-shadow-lg">抖音核心功能</h1>
    <p class="mb-12 text-gray-200">探索抖音带给你的多彩体验</p>
  </section>
  <section class="container mx-auto py-16 grid gap-10 md:grid-cols-2 lg:grid-cols-4">
    <NuxtLink to="/features/intelligent-recommendation" class="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transform hover:-translate-y-2 transition duration-300">
      <div class="mx-auto w-16 h-16 bg-indigo-100 text-indigo-600 flex items-center justify-center rounded-full mb-4 text-3xl">🤖</div>
      <h3 class="text-xl font-semibold mb-2">智能推荐</h3>
      <p class="text-gray-600">基于 AI 算法，精准推荐你感兴趣的视频内容。</p>
    </NuxtLink>
    <NuxtLink to="/features/video-editing" class="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transform hover:-translate-y-2 transition duration-300">
      <div class="mx-auto w-16 h-16 bg-pink-100 text-pink-600 flex items-center justify-center rounded-full mb-4 text-3xl">✂️</div>
      <h3 class="text-xl font-semibold mb-2">视频剪辑</h3>
      <p class="text-gray-600">内置编辑工具，轻松剪辑、拼接、加速、配乐。</p>
    </NuxtLink>
    <NuxtLink to="/features/social-interaction" class="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transform hover:-translate-y-2 transition duration-300">
      <div class="mx-auto w-16 h-16 bg-green-100 text-green-600 flex items-center justify-center rounded-full mb-4 text-3xl">💬</div>
      <h3 class="text-xl font-semibold mb-2">社交互动</h3>
      <p class="text-gray-600">点赞、评论、私信和直播，与好友互动无极限。</p>
    </NuxtLink>
    <NuxtLink to="/features/creator-center" class="group relative p-8 bg-white rounded-2xl shadow-lg hover:shadow-2xl transform hover:-translate-y-2 transition duration-300">
      <div class="mx-auto w-16 h-16 bg-yellow-100 text-yellow-600 flex items-center justify-center rounded-full mb-4 text-3xl">📈</div>
      <h3 class="text-xl font-semibold mb-2">创作者中心</h3>
      <p class="text-gray-600">支持内容变现与数据分析，助力创作者成长。</p>
    </NuxtLink>
  </section>
  <NuxtPage />
</template>
