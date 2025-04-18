<template>
  <section class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FE2C55] via-[#25F4EE] to-[#25F4EE] p-8">
    <NuxtLink to="/features" class="absolute top-6 left-6 px-4 py-2 bg-white text-[#FE2C55] rounded-full shadow hover:bg-gray-100 transition">返回功能页面</NuxtLink>
    <div class="max-w-3xl w-full bg-white rounded-3xl shadow-2xl p-8 transform transition-transform duration-300 group hover:-translate-y-2">
      <div class="flex flex-col items-center">
        <div class="w-20 h-20 bg-indigo-100 text-indigo-600 rounded-full flex items-center justify-center mb-4 text-5xl animate-bounce">
          🤖
        </div>
        <h1 class="text-4xl font-extrabold text-[#25F4EE] mb-4">智能推荐</h1>
        <p class="text-gray-700 mb-6 text-center">基于 AI 算法，精准推荐你感兴趣的视频内容。</p>
        <ul class="list-disc list-inside text-gray-600 space-y-2">
          <li>AI 算法驱动，深度学习用户偏好</li>
          <li>实时分析观看行为，动态优化推荐</li>
          <li>精准画像匹配，高效发现兴趣内容</li>
          <li>持续反馈与学习，推荐更智能</li>
        </ul>
      </div>
    </div>
  </section>
</template>
