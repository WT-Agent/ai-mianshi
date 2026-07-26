<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****3390 完成了字节跳动产品经理 3 分钟自我介绍优化"
  },
  {
    "text": "用户 189****7721 生成了针对离职原因高情商化解的标准说辞"
  },
  {
    "text": "用户 131****2200 完成了阿里 P7 架构师技术面压力防守方案"
  },
  {
    "text": "用户 156****8812 成功运用薪资谈判话术争取到涨薪 25% Offer"
  },
  {
    "text": "用户 175****4499 取得了跨行转岗核心优势提炼与提问范例"
  }
]);
</script>
