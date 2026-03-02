<script setup>
// หากต้องการใช้การ Import รูปภาพเพื่อความเสถียรของ Vite
</script>

<template>
  <section id="hero" class="bg-white overflow-x-hidden">
    <div
      class="container flex flex-col-reverse items-center mx-auto px-6 py-10 lg:flex-row lg:py-20 lg:text-left text-center"
    >
      <div class="flex flex-col mt-10 space-y-10 lg:mt-0 lg:w-1/2">
        <h1
          class="text-4xl font-bold lg:text-6xl text-veryDarkBlue leading-tight"
        >
          More than just shorter links
        </h1>
        <p
          class="text-lg text-grayishViolet lg:text-2xl lg:max-w-md mx-auto lg:mx-0"
        >
          Build your brand’s recognition and get detailed insights on how your
          links are performing.
        </p>

        <div class="mx-auto lg:mx-0">
          <a
            href="#"
            class="inline-block py-5 px-10 text-xl font-bold text-white bg-cyan-500 rounded-full hover:opacity-70 transition-all"
          >
            Get Started
          </a>
        </div>
      </div>
      <div class="w-full lg:w-1/2">
        <img
          src="../assets/undraw_link-shortener_9ro5.svg "
          alt="Hero Illustration"
          class="w-full h-auto object-contain max-w-lg mx-auto lg:max-w-none"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
/* เพิ่มเติม: ป้องกันการที่ตัวอักษรตัดคำไม่สวยในบางขนาดหน้าจอ */
h1 {
  word-spacing: 2px;
}
</style>
