<script setup>
import { computed, ref } from 'vue';

const todos = ref([
    {id: 1, text: 'Vue 배우기', done: false},
    {id: 2, text: 'PrimeVue 써보기', done: false},
    {id: 3, text: '프로젝트 시작하기', done: false}
])

const newTodo = ref('')

const totalCount = computed(() => todos.value.length)
const doneCount = computed(() => {
    return todos.value.filter(todo => todo.done).length
})
const pendingCount = computed(() => {
    return todos.value.filter(todo => !todo.done).length
})
const progress = computed(() => {
    if(totalCount.value === 0){
        return 0
    }
    return Math.round((doneCount.value / totalCount.value) * 100)
})


const addTodo = () => {
    if (newTodo.value.trim() === '') {
        alert('내용을 입력하세요!')
        return
    }

    todos.value.push({
        id: Date.now(),
        text: newTodo.value,
        done: false
    })

    newTodo.value = ''
}

const removeTodo = (id) => {
    todos.value = todos.value.filter(todo => todo.id != id)
}

const toggleDone = (todo) => {
    todo.done = !todo.done
}

const completeAll = () => {
    todos.value.forEach(todo => {
        todo.done = true
    })
}

const clearCompleted = () => {
    todos.value = todos.value.filter(todo => !todo.done)
}
</script>

<template>
<div class="p-6 max-w-2xl mx-auto">
    <h2 class="text-3xl font-bold mb-6">목록</h2>

     <!-- 통계 대시보드 -->
    <div class="grid grid-cols-3 gap-4 mb-6">
      <div class="p-4 bg-blue-100 rounded text-center">
        <div class="text-2xl font-bold text-blue-600">{{ totalCount }}</div>
        <div class="text-sm text-gray-600">전체</div>
      </div>
      <div class="p-4 bg-green-100 rounded text-center">
        <div class="text-2xl font-bold text-green-600">{{ doneCount }}</div>
        <div class="text-sm text-gray-600">완료</div>
      </div>
      <div class="p-4 bg-yellow-100 rounded text-center">
        <div class="text-2xl font-bold text-yellow-600">{{ pendingCount }}</div>
        <div class="text-sm text-gray-600">진행중</div>
      </div>
    </div>
    
    <!-- 진행률 바 -->
    <div class="mb-6">
      <div class="flex justify-between text-sm mb-2">
        <span>진행률</span>
        <span class="font-bold">{{ progress }}%</span>
      </div>
      <div class="w-full bg-gray-200 rounded-full h-4">
        <div 
          class="bg-blue-500 h-4 rounded-full transition-all duration-300"
          :style="{ width: progress + '%' }"
        ></div>
      </div>
    </div>

    <!--입력폼-->
    <div class="flex gap-2 mb-6">
        <input
            v-model="newTodo"
            @keyup.enter="addTodo"
            type="text"
            placeholder="새로운 할 일을 입력해주세요.."
            class="flex-1 px-4 py-2 border border-gray-300 rounded focus:outline-none focus:border-blue-500"
        />
            <button
                @click="addTodo"
                class="px-6 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
            >
                추가
            </button>
    </div>
    <!--액션 버튼들-->
    <div class="flex gap-2 mb-6">
        <button
            @click="completeAll"
            :disabled="totalCount === 0"
            class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600 disabled:opacity-50 disabled:cursor-not-allowed"
        > 
            모두 완료
        </button>
        <button
            @click="clearCompleted"
            :disabled="doneCount === 0"
            class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600 disabled:opacity-50 disabled:cursor-not-allowed">
            완료된 항목 삭제
        </button>
    </div>

    <!--할일 목록-->
    <div class="space-y-2">
        <div
            v-for="todo in todos"
            :key="todo.id"
            class="flex items-center gap-3 p-4 bg-white border rounded hover:shadow-md transition"
        >
        <input
            type="checkbox"
            :checked="todo.done"
            @change="toggleDone(todo)"
            class="w-5 h-5"
        />
        <span
            class="flex-1"
            :class="{'line-through text-gray-400': todo.done}"
        >
            {{ todo.text }}
        </span>

        <button
            @click="removeTodo(todo.id)"
            class="px-3 py-1 bg-red-500 text-white rounded hover:bg-red-600"
        >
            삭제
        </button>
        </div>
    </div>


    <div v-if="todos.length === 0" class="text-center text-gray-500 mt-8">
        할 일이 없슴
    </div>
</div>
</template>