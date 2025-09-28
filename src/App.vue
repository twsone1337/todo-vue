<script setup></script>

<template>
  <div class="flex min-h-screen">
    <div
      class="flex flex-col border border-gray-200 shadow-xl rounded-xl m-auto space-y-8 p-8"
    >
      <h1 class="text-2xl font-bold text-center">To Do List</h1>

      <input
        class="p-2 border border-gray-300 rounded-md focus:outline-none focus:border-dashed focus:border-2 focus:border-black"
        type="text"
        placeholder="New task"
      />
      <input
        class="p-2 border border-gray-300 rounded-md focus:outline-none focus:border-dashed focus:border-2 focus:border-black"
        rounded-md
        type="text"
        placeholder="Task description"
      />
      <button
        class="bg-black border text-white rounded-md p-3 cursor-pointer hover:bg-transparent hover:text-black duration-200"
      >
        Add Task
      </button>
      <b>Total tasks: 0</b>
    </div>
  </div>
</template>
