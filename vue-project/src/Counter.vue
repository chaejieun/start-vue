<script setup>
import { computed, ref } from 'vue';

const count = ref(0)

const increment = () => {
  count.value++
}

const decrement = () => {
  count.value--
}

const reset = () => {
  count.value = 0
}

const isPositive = computed(() => count.value > 0)
const isNegative = computed(() => count.value < 0)
const isZero = computed(() => count.value === 0)

</script>

<template>
  <div class="p-6 max-w-sm mx-auto">
    <h2 class="text-2xl font-bold mb-4">카운터 앱</h2>

    <!--데이터 표시-->
    <div class="text-4xl font-bold text-center mb-6"
      :class="{
        'text-blue-500': isPositive,
        'text-red-500': isNegative,
        'text-gray-500': isZero
      }">
      {{ count }}
    </div>

    <div class="text-center mb-4 h-6">
      <p v-if="isPositive" class="text-blue-500">
          양수입니다!
      </p>
      <p v-else-if="isNegative" class="text-red-500">
          음수입니다!
      </p>
      <p v-else="isZero" class="text-gray-500">
          제로입니다!
      </p>
    </div>


    <!-- 버튼들 -->
     <div class="flex gap-2">
      <button
        @click="decrement"
        class="flex-1 px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600"
        >
        -1
      </button>
      
      <button
        @click="reset"
        class="flex-1 px-4 py-2 bg-gray-500 text-white rounded hover:bg-gray-600"
        >
        초기화
      </button>

      <button
        @click="increment"
        class="flex-1 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      >
      +1
      </button>
     </div>
  </div>
</template>