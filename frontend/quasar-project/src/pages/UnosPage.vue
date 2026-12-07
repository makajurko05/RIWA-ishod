
<template>
  <div class="q-pa-md">

    <q-input v-model="ime" label="Ime" />
    <q-input v-model="prezime" label="Prezime" />

    <q-btn label="Spremi" color="primary" @click="spremi" />

    <q-card class="q-mt-md">
      <q-card-section>
        Ime: {{ ime }} <br />
        Prezime: {{ prezime }}
      </q-card-section>
    </q-card>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')

function spremi() {
  console.log(ime.value, prezime.value)
}
</script>
