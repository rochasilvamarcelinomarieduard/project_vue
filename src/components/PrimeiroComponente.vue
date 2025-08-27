<template>
    <div>
    <h1>Olá Vue</h1>
    <p>Meu nome é: {{ nome }} e trabalho como {{ trabalho }}</p>
    <MultiplosEventos/>
    </div>
</template>

<script>
import MultiplosEventos from './MultiplosEventos.vue';

export default{
    components:{
        MultiplosEventos
    },
    data(){
        return{
            nome: "Duda Rocha",
            trabalho: "Médica",
        }
    }

}
</script>

            

            

        