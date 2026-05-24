<script setup>
import { useRouter } from "vue-router";
const router = useRouter();
console.log(router, "router");

//确保打包之后的图片路径正确
const logoUrl = new URL("@/assets/images/robit.png", import.meta.url).href;

const handleOpen = () => {};

const handleClose = () => {};
</script>

<template>
  <el-aside width="264px">
    <el-menu
      default-active="2"
      class="el-menu-vertical-demo"
      @open="handleOpen"
      @close="handleClose"
    >
      <div class="brand">
        <el-image style="width: 50px; height: 50px" :src="logoUrl" alt="logo" />
        <div class="info-card">
          <h1 class="brand-title">心理健康AI助手</h1>
          <p class="brand-subtitle">管理后台</p>
        </div>
      </div>
      <el-menu-item
        v-for="item in router.options.routes[0].children"
        :key="item.path"
        :index="item.path"
      >
        <el-icon><component :is="item.meta.icon"></component></el-icon>
        <span>{{ item.meta.title }}</span>
      </el-menu-item>
    </el-menu>
  </el-aside>
</template>

<style scoped lang="scss">
.brand {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 10px;
  background-color: #fff;
  border-bottom: 1px solid #e4e7ed;
  .info-card {
    .brand-title {
      font-size: 20px;
      font-weight: bold;
      margin-bottom: 5px;
      color: #1f2937;
    }
    .brand-subtitle {
      font-size: 14px;
      color: #6b7280;
    }
  }
}
</style>
