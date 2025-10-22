<script setup>
    defineProps({
        handleChangeDisplay: Function
    })
</script>

<template>
    <section id="welcome">
    <div class="benefits">
        <h2>Complete este programa<br/>se você quiser...</h2>
        <div>
            <p>✅ Seguir um programa simples com resultados comprovados.</p>
            <p>✅ Ficar em forma, saudável, forte e absolutamente definido.</p>
            <p>✅ Aprender mais sobre academia, treinamento e técnica.</p>
        </div>
    </div>
<div>
<h3>O Plano de Treinamento</h3>
<p>Este plano de treino segue uma estrutura conhecida como <strong>Bro Split</strong>, que divide os treinos em dias específicos para:</p>
<h5><i>
Empurrar (peito, tríceps, ombros) →
Puxar (costas, bíceps) →
Pernas (quadríceps, isquiotibiais, glúteos) →
Repetir
</i></h5>
</div>
    <div class="card challenge">
        <h3>🔥 Seu Desafio</h3>
        <p>Complete todos os treinos e acompanhe seu progresso ao longo do caminho!</p>
        <p>Você aceita?</p>
        <button @click="() => handleChangeDisplay(2)">Começar &rarr;</button>
    </div>
</section>

</template>

<style scoped>
    #welcome,
    .challenge,
    .benefits {
        display: flex;
        flex-direction: column;
    }

    #welcome {
        gap: 1.5rem;
    }

    .benefits {
        gap: 0.5rem;
    }

    .challenge {
        gap: 0.25rem;
    }

    @media (min-width: 640px) {
        #welcome {
            gap: 2rem;
            padding: 1rem 0;
        }

        .benefits {
            gap: 1rem;
        }
    }
</style>
