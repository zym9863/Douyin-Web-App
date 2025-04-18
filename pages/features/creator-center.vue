<template>
  <section class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FE2C55] via-[#FFB86C] to-[#25F4EE] p-8">
    <NuxtLink to="/features" class="absolute top-6 left-6 px-4 py-2 bg-white text-[#FE2C55] rounded-full shadow hover:bg-gray-100 transition">返回功能页面</NuxtLink>
    <div class="max-w-3xl w-full bg-white rounded-3xl shadow-2xl p-8 transform transition-transform duration-300 group hover:-translate-y-2">
      <div class="flex flex-col items-center">
        <div class="w-20 h-20 bg-yellow-100 text-yellow-600 rounded-full flex items-center justify-center mb-4 text-5xl animate-pulse">
          📈
        </div>
        <h1 class="text-4xl font-extrabold text-[#FE2C55] mb-4">创作者中心</h1>
        <p class="text-gray-700 mb-6 text-center">在这里，创作者可以利用多种工具提升内容质量、粉丝互动，并实现收益。</p>
        <ul class="list-disc list-inside text-gray-600 space-y-2 text-left">
          <li>多渠道变现：打赏、广告分成、品牌合作</li>
          <li>深度数据分析：实时监测播放量、互动率、粉丝画像</li>
          <li>成长工具：趋势洞察、内容优化建议、专项活动</li>
          <li>社区支持：专属社群、创作者学院、在线研讨会</li>
        </ul>
      </div>
    </div>
  </section>
</template>
