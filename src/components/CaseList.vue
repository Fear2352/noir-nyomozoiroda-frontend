<script>
import axios from 'axios';

    export default {
        props: {
            cases: Array
        },

        methods: {
            async updateCase(index) {
                try {
                    let response = await axios.put('http://localhost:8000/api/cases/'+index);
                    this.$emit('refreshCases');
                } catch (error) {
                    alert(error.response?.data?.uzenet ?? error.message);
                }
            }
        },

        emits: ['refreshCases']
    }
</script>

<template>
    <div class="row">
        <h1 class="text-warning mt-3">Folyamatban lévő bűnügyi akták</h1>
        <div class="col-lg-4 gap-2 my-2" v-for="(casee, index) in cases">
            <div class="card bg-secondary-subtle">
                <div class="card-body">
                    <h5 class="card-title text-warning">{{ casee.title }}</h5>
                    <p class="card-text">{{ casee.description }}</p>
                    <p class="card-text">Suspects:</p>
                    <ul class="list-group w-25 ms-5 text-center" v-if="casee.suspects.length > 0">
                        <li class="list-group-item" v-for="(suspect, index) in casee.suspects">
                            {{ suspect.name }}
                        </li>
                    </ul>
                    <p class="card-text" v-else>None yet</p>
                    <div class="d-flex mt-3">
                        <button @click="updateCase(casee.id)" class="btn ms-auto" :class="[casee.is_solved ? 'btn-success' : 'btn-warning']">{{ casee.is_solved ? 'MEGOLDVA' : 'Ügy lezárása'}}</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style>

</style>
