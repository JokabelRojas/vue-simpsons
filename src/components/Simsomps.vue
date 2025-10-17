<template>
    <section v-if="simpson && simpson.id>0">
        <h1>Los Simpsons</h1>
        <h2>SIMPSON #{{ simpson?.id }}</h2>
        <h3>Mi nombre es {{ simpson?.name }}</h3>
        <img :src="`https://cdn.thesimpsonsapi.com/200${simpson?.image}`" :alt="simpson?.name">
        <button 
         @click="simpsonId++">Siguiente</button>
        <button :disabled="simpsonId===1"
         @click="simpsonId--">Anterior</button>
        <ul>
            <li v-for="frase in simpson.frases">{{ frase }}</li>
        </ul>

    </section>
</template> 

<script setup lang="ts">
import { ref, watch } from 'vue';
import { useSimpson } from '../composable/useSimpson';
import type { SimsompsResponse } from '../interfaces/simsompsResponse';



interface simpsons{
    id:number;
    name:string;
    image:string;
    frases:string[];
    genero:string;

}
const simpson = ref<simpsons|null>(null)
const simpsonId = ref(1);
const {data} = useSimpson<SimsompsResponse>(
    ()=>`https://thesimpsonsapi.com/api/characters/${simpsonId.value}`
);

watch(data,(newSimpson)=>{
    if (!newSimpson) return;

    simpson.value = {
        id:newSimpson.id,
        name:newSimpson.name,
        image:newSimpson.portrait_path,
        frases: newSimpson.phrases,
        genero:newSimpson.gender
    }
})


</script>

<style lang="css" scoped>
section{
    display: flex;
    flex-direction: column;
    gap: 10px;
    align-items: center;
    border: solid;
    border-color: rgb(117, 117, 117);
    border-radius: 40px;

}

button{
    background-color: palevioletred;
    margin: 4px;
}

</style>