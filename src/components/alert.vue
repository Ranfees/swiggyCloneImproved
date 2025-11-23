<template>
  <div v-if="isSmallScreen" class="alert-overlay">
    <div class="alert-box">
      <h3>This site works best on big screens</h3>
      <p>Please use desktop or rotate your device.</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isSmallScreen: false
    };
  },
  mounted() {
    this.checkSize();
    window.addEventListener("resize", this.checkSize);
  },
  beforeUnmount() {
    window.removeEventListener("resize", this.checkSize);
  },
  methods: {
    checkSize() {
      this.isSmallScreen = window.innerWidth < 300;
    }
  }
};
</script>

<style>
.alert-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0,0,0,0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  z-index: 9999;
}

.alert-box {
  background: #222;
  padding: 25px;
  border-radius: 10px;
  text-align: center;
}
</style>
