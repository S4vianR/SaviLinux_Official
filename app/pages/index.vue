<template>
  <div class="h-svh w-svw font-inter">
    <NavBar />
    <main class="p-4 h-11/12 w-full bg-slate-50 flex items-start justify-start">
      <header class="mx-auto flex flex-col items-center justify-center">
        <h1 class="flex text-4xl text-white font-bold font-rubik">
          <span class="p-1 rounded-l-lg bg-green-500">¡Bienvenid@</span>
          <span class="p-1 bg-yellow-700">a</span>
          <span class="p-1 rounded-r-lg bg-red-500">SaviLinux!</span>
        </h1>
        <span class="text-center text-lg font-medium text-slate-700">
          Un sistema operativo basado en Linux para todos
        </span>
      </header>
    </main>
  </div>
</template>

<script setup>
// Setup del titulo de la página
useHead({
  title: 'SaviLinux - Home',
  meta: [
    { name: 'description', content: 'Página principal de SaviLinux' }
  ]
})
</script>