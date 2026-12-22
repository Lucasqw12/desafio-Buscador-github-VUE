<script setup>
import { ref } from 'vue'
import axios from 'axios'
import { Search } from 'lucide-vue-next'
import CartaoPerfil from './components/CartaoPerfil.vue'

const textoBusca = ref("")
const dadosPerfil = ref(null)
const indicadorCarregamento = ref(false)
const mensagemErro = ref("")

async function buscarPerfilGithub() {

  const nomeUsuarioLimpo = textoBusca.value.trim()
if (!nomeUsuarioLimpo) {
    return
  }

  indicadorCarregamento.value = true
  mensagemErro.value = ''
  dadosPerfil.value = null

  try {
    const resposta = await axios.get(`https://api.github.com/users/${nomeUsuarioLimpo}`)
    dadosPerfil.value = resposta.data
  } catch (erro) {
    if (erro.response?.status === 404) {
      mensagemErro.value = 'Usuário não encontrado no GitHub.'
    } else {
      mensagemErro.value = 'Erro ao conectar com o GitHub. Tente novamente.'
    }
  } finally {
    indicadorCarregamento.value = false
  }
}

</script>


<template>
  <main class="pagina-buscador">
    <header class="cabecalho-principal">
      <h1>BUSCADOR DE PERFIL GITHUB</h1>

    </header>

    <form class="formulario-busca" @submit.prevent="buscarPerfilGithub">


      <!-- search é um coponente vue que vem de uma biblioteca -->
      <span class="icone-lupa">
        <Search :size="18" />
      </span>


      <!-- v-model: fica vigiando o que o usuário digita aqui e entrega direto para guardar dentro da variável textoBusca -->
      <input type="text" v-model="textoBusca" placeholder="digite o username do github">
      <button type="submit">BUSCAR PERFIL</button>
    </form>
    <section class="area-resultados">
      <div class="estado-carregamento" v-if="indicadorCarregamento">
        <p>Buscando o perfil do git</p>
      </div>


      <div class="estado-erro" v-else-if="mensagemErro">
        {{ mensagemErro }}
      </div>
      
      <CartaoPerfil :dadosPerfil="dadosPerfil" v-else-if="dadosPerfil"/>

      
    </section>
  </main>
</template>


<style scoped>
.pagina-buscador{
  min-height: 100vh;
  background-color: #0b0e14;
  background-image: radial-gradient(circle at top, #131b2e 0%, #0b0e14 70%);
  color: #f0f6fc;
  font-family: 'segoe UI' , sans-serif;
  padding: 40px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.cabecalho-principal{
  text-align: center;
  margin-bottom: 32px;

}
.cabecalho-principal h1{
  font-size: 2rem;
  letter-spacing: 1px;
  font-weight: 800;
  text-transform: uppercase;
  background: linear-gradient(90deg, #34d399, #38bdf8);
  display: inline-block;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;

}

.formulario-busca{
  display: flex;
  align-items: center;
  gap: 10px; 
  width: 100%;
  max-width: 680px;
  justify-content: space-between;
  background-color: #131722;
  border: 1px solid rgba(139, 92, 246, 0.35);
  border-radius: 12px;
  padding: 6px 6px 6px 16px;
  box-shadow: 0 0 25px rgba(52, 211, 153, 0.08);
}

.formulario-busca div{
   display: flex;
   align-items: center;
   gap: 10px ;
   flex: 1;
   color: #8b949e;
}

.formulario-busca input{
  background: transparent;
  border: none;
  outline: none;
  color: #f0f6fc;
  width: 100%;
  font-size: 0.95rem;
}

.formulario-busca button{
  background: linear-gradient(90deg, #34d399, #10b981);
  color: #052e16;
  font-weight: 700;
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  cursor: pointer;
 box-shadow: 0 0 16px rgba(52,211, 153, 0.35 );
 white-space: nowrap;

}

.area-resultados{
  width: 100%;
  max-width: 680px;
  margin-top: 32px;
 }

 

 .estado-erro{
  text-align: center;
  padding: 16px;
  border-radius: 12px;
  font-size: 0.95rem;
  color: #fd4e4e;
  background-color: rgba(248,113, 113, 0.1);
  border: 1px solid rgba(248, 113, 113, 0.3);

 }

 .estado-carregamento{
  text-align: center;
  padding: 16px;
  border-radius: 12px;
  font-size: 0.95rem;
  color: #38bdf8;

 }


</style>