<script setup>
defineProps({ dadosPerfil: Object })
</script>

<template>
    <article class="cartao-perfil">
        <p class="status-sucesso"> </p>

        <div class="coluna-identidade">
            <img :src="dadosPerfil.avatar_url" alt="avatar do usuario">
            <div class="informacoes">
            <span class="tag-username">
                @{{ dadosPerfil.login }} <!--mostra o @ fixo junto com o nome de usuário do GitHub.-->
            </span>

            <h2>
                {{ dadosPerfil.name || dadosPerfil.login }} 
            </h2>

            <p class="localizacao">
                {{ dadosPerfil.location || 'Localização não informada' }}
            </p>
            </div>


            <p class="bio">
                {{ dadosPerfil.bio || 'sem biografia cadastrada' }}
            </p>
        </div>

        <div class="coluna-metricas">
            <div class="grade-dados">
                <div class="caixa-gemeos">
                    <div class="caixa-dado">
                        <span class="texto-card">
                            SEGUIDORES
                        </span>
                        <strong>
                            {{ dadosPerfil.followers }} <!--coloca direto na tela o total de seguidores do perfil.-->
                        </strong>


                    </div>

                    <div class="caixa-dado">
                        <span class="texto-card">
                            REPOSITÓRIOS PUBLICOS
                        </span>
                        <strong>
                            {{ dadosPerfil.public_repos }}
                        </strong>
                    </div>
                </div>
                <div class="solo">
                    <div class="caixa-dado">
                        <span class="texto-card">
                            SEGUINDO
                        </span>
                        <strong>
                            {{ dadosPerfil.following }}
                        </strong>
                    </div>
                </div>


            </div>
            <div class="botao">
            <!--só avisa ao Vue onde encaixar cada informação depois que ela chegar.-->
            <a class="botao-github" :href="dadosPerfil.html_url" target="_blank"> ABRIR PERFIL DO GITHUB</a>
            </div>
        </div>
    </article>
</template>

<style scoped>
.cartao-perfil {
    background-color: #262527;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 0 30px rgba(52, 211, 153, 0.45);
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    gap: 24px;

}

.status-sucesso {
    grid-column: 1/-1;
    font-size: 0.75rem;
    letter-spacing: 1.5px;
    color: #8b949e;
    margin: 0;
}

.coluna-identidade img {
    width: 96px;
    height: 96px;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid #34d399;
    box-shadow: 0 0 18px rgba(52, 211, 153, 0.35);
}

.tag-username {
    display: inline-block;
    margin-top: 12px;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 0.8rem;
    color: #34d399;
    border: 1px solid rgba(52, 211, 153, 0.3);
}

.coluna-identidade h2 {
    font-size: 1.35rem;
    margin: 8px 0 4px;

}

.localizacao {
    color: #8b949e;
    font-size: 0.85rem;
}

.bio {
    background-color: #161b26;
    border: 1px solid #262d3d;
    border-radius: 10px;
    padding: 12px;
    margin-top: 14px;
    font-size: 0.85rem;
    color: #c9d1d9;
    line-height: 1.4;
}

.cartao-perfil {
    background-color: #131722;
    border: 1px solid rgba(8, 81, 236, 0.45);
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 0 30px rgba(2, 136, 245, 0.25);
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    gap: 24px;
}

.grade-dados {

    display: flex;
    flex-direction: column;
    gap: 12px;
    
}

.caixa-dado {
    background-color: #161b26;
    border: 1px solid rgba(255, 255, 255, 0.80);
    padding: 7px;
    border-radius: 16px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 50%;
}

.texto-card {
    margin: 0;
    color: #94a3b8;
    font-size: 0.68rem;
    font-weight: 500;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    text-align: center;
}

.caixa-dado strong {
    margin: 0;
    color: #f8fafc;
    font-size: 1.65rem;
    font-weight: 700;
    line-height: 1.1;
    font-variant-numeric: tabular-nums;
    text-align: center;
}

.caixa-gemeos {
    display: flex;
    gap: 10px;
    height: 80;
}

.solo {
    display: flex;
    justify-content: center;
    & .caixa-dado{
        width: 100%;
    }
}

  
  .botao-github {
  width: 100%;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 13px 18px;
  border-radius: 10px;
  background-color: rgba(16, 185, 129, 0.12);
  border: 1px solid #2ee58d;
  color: #f8fafc;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  text-decoration: none;
  height: 35px;
}

.botao-github:hover {
  background-color: rgba(16, 185, 129, 0.22);
  box-shadow:
    0 0 26px rgba(46, 229, 141, 0.4),
    inset 0 0 16px rgba(46, 229, 141, 0.2);
}

.seta-botao {
  color: #2ee58d;
}

.botao {
    
    margin-top: 17%;
}

.informacoes{
  display: grid;
  align-items: center;
  justify-content: center;
  margin-left: 35%;
 margin-top: -100px;
 
    
}

</style>
