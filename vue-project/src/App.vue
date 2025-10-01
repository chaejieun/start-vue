<script setup>
import { ref } from 'vue'
import TodoItem from './components/TodoItem.vue'

const message = ref('Hello World!')
const isRed = ref(true)
const color = ref('green')

const show = ref(true)
const list = ref([1,2,3])

const text = ref('수정하세요')
const checked = ref(true)
const checkedNames = ref(['잭'])
const picked = ref('하나')
const selected = ref('A')
const multiSelected = ref(['A'])
const groceryList = ref([
  { id: 0, text: '채소' },
  { id: 1, text: '치즈' },
  { id: 2, text: '사람들이 먹어야 하는 그 밖의 것들' }
])

function toggleRed() {
    isRed.value = !isRed.value
}

function toggleColor() {
    color.value = color.value === 'green' ? 'blue' : 'green'
}

function reverseMessage() {
    message.value = message.value.split('').reverse().join('')
}

function notify(){
    alert('이동이 차단되었습니다')
}
</script>

<template>
  <h1>{{ message }}</h1>

  <button @click="reverseMessage"> 메시지 뒤집기</button>
  <button @click="message += '!'">"!" 추가</button>
   <a href="https://vuejs.org" @click.prevent="notify">
      e.preventDefault()가 적용된 링크
    </a>

   <p>
    <span :title="message"> 마우스를 몇 초 동안 이곳에 올려두면 동적으로 바인딩된 제목을 볼 수 있습니다</span>
   </p>
   <p :class="{red:isRed}" @click="toggleRed">
    이 텍스트는 빨간색이어야 합니다. 하지만 클릭하면 토글됩니다
   </p>

   <button @click="show = !show">목록 토글</button>
   <button @click="list.push(list.length + 1)">숫자 추가</button>
   <button @click="list.pop()">숫자 제거</button>
   <button @click="list.reverse()">목록 뒤집기</button>

    <ul v-if="show && list.length">
        <li v-for="item of list">{{ item }}</li>
    </ul>
    <p v-else-if="list.length">목록이 비어있지 않지만, 숨겨져 있습니다.</p>
    <p v-else>목록이 비어 있습니다.</p>

    <h2>텍스트 입력</h2>
    <input v-model="text">
    <p>{{text}}</p>

    <h2>체크박스</h2>
    <input type="checkbox" id="checkbox" v-model="checked">
    <label for="checkbox"> 체크됨: {{checked}}</label>

    <h2>다중 체크박스</h2>
      <input type="checkbox" id="jack" value="Jack" v-model="checkedNames">
      <label for="jack">Jack</label>
      <input type="checkbox" id="john" value="John" v-model="checkedNames">
      <label for="john">John</label>
      <input type="checkbox" id="mike" value="Mike" v-model="checkedNames">
      <label for="mike">Mike</label>
      <p>체크된 이름: {{ checkedNames }}</p>

      <h2>라디오</h2>
      <input type="radio" id="one" value="One" v-model="picked">
      <label for="one">One</label>
      <br>
      <input type="radio" id="two" value="Two" v-model="picked">
      <label for="two">Two</label>
      <p>선택됨: {{ picked }}</p>

      <h2>셀렉트</h2>
      <select v-model="selected">
        <option disabled value="">하나를 선택하세요</option>
        <option>A</option>
        <option>B</option>
        <option>C</option>
      </select>
      <p>선택됨: {{ selected }}</p>

      <h2>다중 선택</h2>
      <select v-model="multiSelected" multiple style="width:100px">
        <option>A</option>
        <option>B</option>
        <option>C</option>
      </select>
      <p>선택됨: {{ multiSelected }}</p>


    <ol>
       <TodoItem
             v-for="item in groceryList"
             :todo="item"
             :key="item.id"
           ></TodoItem>
    </ol>
</template>

<style>
button, a {
  display: block;
  margin-bottom: 1em;
}
.red {
  color: red;
}
</style>