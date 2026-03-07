<template>
    <div class="conversor">
        <h2>Converter {{ moedaA }} para {{ moedaB }}</h2>
        <input type="text" v-bind:placeholder="moedaA" v-model="moedaA_value">
        <button @click="converter">Converter</button>
        <h2>{{ moedaB_value }}</h2>
    </div>
</template>

<script>
    export default {
        // eslint-disable-next-line vue/multi-word-component-names
        name: 'Conversor',
        props: ['moedaA', 'moedaB'],
        methods: {
            converter() {
                let api_moedas = this.moedaA + "-" + this.moedaB;
                let url = "https://economia.awesomeapi.com.br/last/" + api_moedas;
                let de_para = this.moedaA + this.moedaB;  
                de_para = de_para.toUpperCase();
                // 2. Use fetch para pegar os dados
                fetch(url)
                    .then(response => {
                        return response.json()
                    })
                    .then(json => {
                        let cotacao = json[de_para].bid;
                        this.moedaB_value = (cotacao * parseFloat(this.moedaA_value)).toFixed(2);
                        console.log(`A cotação do Dólar é: R$ ${cotacao}`);
                    })
                    .catch(error => console.error("Erro ao buscar cotação:", error));
            }
        },
        data() {
            return {
                moedaA_value: "",
                moedaB_value: 0
            }
        }
    }   
</script>

<style scoped>
    .conversor {
        max-width: 300px;
        box-shadow: 0 8px 16px rgba(0, 0, 0, 0.2);
        padding: 20px;
        border: 1px solid #ccc;
        border-radius: 5px;
        margin: 20px;
    }
</style>
