<template>
  <section class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FE2C55] via-[#FFB6C1] to-[#25F4EE] p-8">
    <NuxtLink to="/features" class="absolute top-6 left-6 px-4 py-2 bg-white text-[#FE2C55] rounded-full shadow hover:bg-gray-100 transition">返回功能页面</NuxtLink>
    <div class="max-w-3xl w-full bg-white rounded-3xl shadow-2xl p-8 transform transition-transform duration-300 group hover:-translate-y-2">
      <div class="flex flex-col items-center">
        <div class="w-20 h-20 bg-pink-100 text-pink-600 rounded-full flex items-center justify-center mb-4 text-5xl animate-spin">
          ✂️
        </div>
        <h1 class="text-4xl font-extrabold text-[#FE2C55] mb-4">视频剪辑</h1>
        <p class="text-gray-700 mb-6 text-center">内置多种强大工具，让你在移动端也能轻松剪辑与创作。</p>
        <ul class="list-disc list-inside text-gray-600 space-y-2 text-left">
          <li>基本剪辑：裁剪、拼接，精准编辑每一帧</li>
          <li>特效滤镜：多种滤镜和转场效果，一键应用</li>
          <li>速度控制：支持快放、慢放，创造独特画面节奏</li>
          <li>配乐与字幕：添加音乐、文字和动态贴纸</li>
        </ul>
      </div>
    </div>
  </section>
</template>
