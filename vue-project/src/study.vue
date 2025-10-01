<script setup>
import { ref, onMounted } from 'vue'

const title = ref('초기 제목')
const counter = ref(0)

// 컴포넌트가 마운트될 때 실행
onMounted(() => {
  console.log('마운트됨! title:', title.value)

  // 3초마다 제목 변경
  setInterval(() => {
    counter.value++
    title.value = `동적 제목 ${counter.value}번째`
    console.log('업데이트된 title:', title.value)
  }, 3000)
})

function changeTitle() {
  const randomTitles = [
    '멋진 제목!',
    '채채의 컴포넌트',
    'Vue 3 연습중',
    '반응형 제목',
    '클릭으로 변경됨'
  ]
  const randomIndex = Math.floor(Math.random() * randomTitles.length)
  title.value = randomTitles[randomIndex]
  console.log('버튼으로 변경된 title:', title.value)
}
</script>

<template>
  <div>
    <h2>{{ title }}</h2>
    <button @click="changeTitle">제목 랜덤 변경</button>
    <p>카운터: {{ counter }}</p>
  </div>
</template>

<style scoped>
h2 {
  color: #007bff;
  transition: all 0.3s ease;
}

button {
  background: #28a745;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 5px;
  cursor: pointer;
  margin: 10px 0;
}

button:hover {
  background: #218838;
}
</style>