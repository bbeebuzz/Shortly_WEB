<script setup>
import { ref } from "vue";
const isOpen = ref(false);
</script>

<template>
  <nav
    class="relative flex items-center justify-between p-6 mx-auto max-w-7xl bg-white"
  >
    <div class="flex items-center gap-8">
      <img src="../assets/logo.svg" alt="Shortly Logo" />
      <div class="hidden lg:flex gap-8 text-grayishViolet font-bold">
        <a href="#" class="hover:text-veryDarkBlue">Features</a>
        <a href="#" class="hover:text-veryDarkBlue">Pricing</a>
        <a href="#" class="hover:text-veryDarkBlue">Resources</a>
      </div>
    </div>

    <div class="hidden lg:flex items-center gap-8">
      <a href="#" class="text-grayishViolet font-bold hover:text-veryDarkBlue"
        >Login</a
      >
      <a
        href="#"
        class="px-6 py-2 text-white bg-cyan-500 rounded-full font-bold hover:opacity-70"
      >
        Sign Up
      </a>
    </div>

    <button
      @click="isOpen = !isOpen"
      :class="{ open: isOpen }"
      class="z-50 block lg:hidden focus:outline-none hamburger"
    >
      <span class="hamburger-top"></span>
      <span class="hamburger-middle"></span>
      <span class="hamburger-bottom"></span>
    </button>

    <div
      v-show="isOpen"
      class="absolute flex flex-col items-center py-8 mt-10 space-y-6 font-bold bg-darkViolet text-white left-6 right-6 top-20 rounded-xl z-40"
    >
      <a href="#" class="hover:text-cyan-500">Features</a>
      <a href="#" class="hover:text-cyan-500">Pricing</a>
      <a href="#" class="hover:text-cyan-500">Resources</a>
      <div class="w-full border-t border-gray-500 opacity-20"></div>
      <a href="#" class="hover:text-cyan-500">Login</a>
      <a href="#" class="w-full py-3 text-center bg-cyan-500 rounded-full"
        >Sign Up</a
      >
    </div>
  </nav>
</template>

<style scoped>
.hamburger {
  width: 24px;
  height: 24px;
  position: relative;
}
.hamburger-top,
.hamburger-middle,
.hamburger-bottom {
  position: absolute;
  width: 24px;
  height: 2px;
  background: #9c9c9c;
  transition: all 0.3s;
}
.hamburger-middle {
  transform: translateY(7px);
}
.hamburger-bottom {
  transform: translateY(14px);
}
.open .hamburger-top {
  transform: rotate(45deg) translateY(6px) translateX(6px);
}
.open .hamburger-middle {
  display: none;
}
.open .hamburger-bottom {
  transform: rotate(-45deg) translateY(6px) translateX(-6px);
}
</style>
