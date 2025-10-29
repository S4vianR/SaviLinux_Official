<template>
  <div class="h-1/12 flex items-center justify-between p-2 bg-slate-800 text-white">
    <nuxt-img src="/logo.png" alt="SaviLinux Logo" class="w-16 aspect-square rounded-full"></nuxt-img>
    <ul class="flex gap-4 text-md font-semibold">
      <nuxt-link to="/" id="nav-home">Inicio</nuxt-link>
      <nuxt-link to="/descargas" id="nav-downloads">Descargas</nuxt-link>
      <nuxt-link to="/contacto" id="nav-contact">Contacto</nuxt-link>
    </ul>
  </div>
</template>

<script lang="ts" setup>
onMounted(() => {
  // Lógica adicional para la barra de navegación, obtener la ruta actual, y agregar a dicho elemento un "text-white" y a los demás "text-slate-500"
  const routes = ['home', 'downloads', 'contact'];
  const currentRoute = useRoute().path.replace('/', '') || 'home';
  routes.forEach(route => {
    const navElement = document.getElementById(`nav-${route}`);
    if (navElement) {
      if (route === currentRoute) {
        navElement.classList.add('text-white');
        navElement.classList.remove('text-slate-500');
      } else {
        navElement.classList.add('text-slate-500');
        navElement.classList.remove('text-white');
      }
    }
  });
});
</script>

<style></style>