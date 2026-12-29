<script>
import axios from 'axios';
import CaseList from './components/CaseList.vue';
import SuspectRegistry from './components/SuspectRegistry.vue';


  export default {
    data() {
      return {
        currentPage: 'cases',
        cases: [],
        suspects: []
      }
    },

    components: {
      CaseList,
      SuspectRegistry
    },

    methods: {
      async getCases() {
        try {
          let response = await axios.get('http://localhost:8000/api/cases');
          this.cases = [];
          response.data.data.map((casee) => this.cases.push(casee));
        } catch (error) {
          alert(error);
        }
      },

      async getSuspects() {
        try {
          let response = await axios.get('http://localhost:8000/api/suspects');
          this.suspects = [];
          response.data.data.map((suspect) => this.suspects.push(suspect));
        } catch (error) {
          alert(error);
        }
      }
    },

    mounted() {
      this.getCases();
      this.getSuspects();
    }
  }

</script>

<template>
  <nav class="navbar navbar-dark bg-secondary-subtle navbar-expand-lg bg-body-tertiary border-bottom border-2 border-warning">
    <div class="container container">
      <a class="navbar-brand text-warning" href="#">NOIR NYOMOZÓ IRODA</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav ms-auto mb-2 mb-lg-0">
          <li class="nav-item">
            <button class="nav-link" @click="() => currentPage = 'cases'">Akták</button>
          </li>
          <li class="nav-item">
            <button class="nav-link" @click="() => currentPage = 'suspects'">Gyanúsítottak</button>
          </li>
        </ul>
      </div>
    </div>
  </nav>
  <div class="container">
    <CaseList v-if="currentPage == 'cases'" :cases="cases" @refresh-cases="getCases"></CaseList>
    <SuspectRegistry v-else :cases="cases" :suspects="suspects" @refresh-suspects="() => {getSuspects(); getCases();}"></SuspectRegistry>
  </div>
</template>

<style>
  body {
    font-family:'Times New Roman', Times, serif;
  }
</style>
