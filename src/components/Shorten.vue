<script setup></script>

<template>
  <section id="shorten" class="relative px-6 bg-[#f0f1f6] pb-20">
    <div class="max-w-5xl mx-auto">

      <div class="flex flex-col mt-6 space-y-4">
        
        <div v-for="i in 3" :key="i" class="flex flex-col items-center justify-between w-full p-6 bg-white rounded-lg md:flex-row shadow-sm">
          <p class="font-bold text-veryDarkBlue text-center md:text-left truncate w-full md:w-auto">
            https://www.frontendmentor.io
          </p>
          
          <div class="flex flex-col items-center w-full mt-4 border-t pt-4 space-y-4 md:flex-row md:w-auto md:mt-0 md:border-none md:pt-0 md:space-y-0 md:space-x-4">
            <p class="font-bold text-cyan-500">https://rel.ink/k4lKwu</p>
            <button 
              :class="i === 2 ? 'bg-darkViolet' : 'bg-cyan-500'" 
              class="w-full px-8 py-2 text-white rounded-lg md:w-auto hover:opacity-70 transition-all"
            >
              {{ i === 2 ? 'Copied!' : 'Copy' }}
            </button>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped></style>
