<script setup>
import Siderbar from "./Siderbar.vue";
import Navbar from "./Navbar.vue";
</script>

<template>
  <div class="backend-layout">
    <el-container>
      <Siderbar></Siderbar>
      <el-container>
        <Navbar></Navbar>
        <el-main>
          <router-view></router-view>
        </el-main>
      </el-container>
    </el-container>
  </div>
</template>

<style lang="scss" scoped>
.backend-layout {
  height: 100vhvh;
}
</style>
