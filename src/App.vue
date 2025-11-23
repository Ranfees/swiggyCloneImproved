<template>
  <div>
    <alert />   
    <navbar />
    <router-view />
  </div>
</template>

<script>
import navbar from "./components/navbar.vue";
import alert from "./components/alert.vue";

export default {
  components: {
    navbar,
    alert
  }
}
</script>
