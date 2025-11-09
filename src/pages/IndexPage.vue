<template>
  <q-page v-touch-pan.vertical.prevent.mouse="handlePan" class="flex flex-center text-white">
    <div class="row">
      <q-input v-model="data.name" placeholder="Enter counter name" filled input-class="text-center text-h5 text-white" color="orange" />
    </div>
    <div class="row full-width items-center">
      <div class="col text-center">
        <q-btn v-touch-repeat:300:300:300:300:50.mouse="decreaseCounter"  @click="decreaseCounter" round icon="remove" size="xl" />
      </div>
      <div class="col text-center text-h2">{{ data.counter }}</div>
      <div class="col text-center">
        <q-btn v-touch-repeat:300:300:300:300:50.mouse="increaseCounter" @click="increaseCounter" round icon="add" size="xl" />
      </div>
    </div>
    <div class="row">
      <q-btn @click="resetCounter" round icon="restart_alt" size="xl" />
    </div>
  </q-page>
</template>

<script setup>
import { onMounted, reactive, ref,watch, watchEffect } from 'vue';
import { useQuasar } from 'quasar';

const $q = useQuasar()

const data = reactive({
  counter: 0,
  name: ''
})

watch(data, (v) => {
  $q.localStorage.set('data', v)
})

const increaseCounter = () => {
  return data.counter++;
}

const decreaseCounter = () => {
  if (data.counter > 0) return data.counter--;
}

const resetCounter = () => {
  return data.counter = 0
}

onMounted(() => {
  const savedData = $q.localStorage.getItem('data')
  if (savedData) Object.assign(data, savedData)
})

const handlePan = (e) => {
  if (e.delta.y < 0) return increaseCounter()
  else return decreaseCounter()
}
</script>

<style scoped>
.q-page {
  max-width: 700px;
  margin: 0 auto;
}
</style>