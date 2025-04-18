<template>
  <section class="min-h-screen flex flex-col items-center justify-center bg-gradient-to-br from-[#FE2C55] via-[#25F4EE] to-[#25F4EE] p-8">
    <NuxtLink to="/features" class="absolute top-6 left-6 px-4 py-2 bg-white text-[#FE2C55] rounded-full shadow hover:bg-gray-100 transition">返回功能页面</NuxtLink>
    <div class="max-w-3xl w-full bg-white rounded-3xl shadow-2xl p-8 transform transition-transform duration-300 group hover:-translate-y-2">
      <div class="w-20 h-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-4 text-5xl animate-ping">
        💬
      </div>
      <h1 class="text-4xl font-extrabold text-[#25F4EE] mb-4">社交互动</h1>
      <p class="text-gray-700 mb-6 text-center">点赞、评论、私信和直播，与好友互动无极限。</p>
      <ul class="list-disc list-inside text-gray-600 space-y-2 text-left">
        <li>实时点赞：一键表达喜爱，互动更及时</li>
        <li>多维评论：文字、表情、图片多种表达方式</li>
        <li>私信沟通：私密聊天，随时保持联系</li>
        <li>互动直播：实时连麦，分享精彩瞬间</li>
      </ul>
    </div>
  </section>
</template>


