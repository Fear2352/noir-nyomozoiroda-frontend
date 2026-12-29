<script>
import axios from 'axios';

    export default {
        data() {
            return {
                newSuspect: {
                    name: '',
                    danger_level: '',
                    proceeding_id: 0
                }
            }
        },

        props: {
            suspects: Array,
            cases: Array
        },

        methods: {
            async postSuspect() {
                if (this.newSuspect.danger_level.trim() == '' || this.newSuspect.name.trim() == '' || this.newSuspect.proceeding_id == 0) {
                    alert('Töltsön ki minden mezőt!');
                    return;
                }

                try {
                    let response = await axios.post('http://localhost:8000/api/suspects', {...this.newSuspect});
                    this.newSuspect = {
                        name: '',
                        danger_level: '',
                        proceeding_id: 0
                    }
                    this.$emit('refreshSuspects');
                } catch (error) {
                    console.log(error);
                }
            }
        },

        emits: ['refreshSuspects']
    }
</script>

<template>
    <h1 class="text-warning mt-2">Gyanúsítottak nyílvántartása</h1>
    <div class="row">
        <div class="d-flex gap-2 p-3 border rounded-2 border-secondary-subtle bg-secondary-subtle">
            <input type="text" class="form-control" id="exampleFormControlInput1" placeholder="" v-model="newSuspect.name">

            <input type="text" class="form-control" id="exampleFormControlInput1" placeholder="VESZÉLYESSÉGI SZINT.." v-model="newSuspect.danger_level">

            <select class="form-select" v-model="newSuspect.proceeding_id" aria-label="Default select example">
                <option selected value="0">Ügy</option>
                <option :value="casee.id" v-for="(casee, index) in cases">{{ casee.title }}</option>
            </select>

            <button class="btn btn-warning" @click="postSuspect">Gyanúsított hozzáadása</button>
        </div>
    </div>

    <table class="table mt-4">
        <thead>
            <tr>
            <th scope="col">ID</th>
            <th scope="col">Név</th>
            <th scope="col">Veszélyességi szint</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="(suspect, index) in suspects">
                <th scope="row">{{ suspect.id }}</th>
                <td :class="[suspect.danger_level == 'Nagy' ? 'text-danger' : '']">{{ suspect.name }}</td>
                <td>{{suspect.danger_level}}</td>
            </tr>
        </tbody>
        </table>
</template>

<style>

</style>