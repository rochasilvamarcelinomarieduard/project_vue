<template>
    <img :src="avatar" :alt="descricao">
    <MudarImagem/>
</template>

<script>
import MudarImagem from './MudarImagem.vue';

export default{
    name: 'Picture',
    components:{
        MudarImagem
    },
    data(){
        return{
            avatar: '/img/avatar.jpg',
            descricao: "Duda Rocha"
        }
    }
}
</script>