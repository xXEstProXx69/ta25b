
<script setup>
import axios from 'axios';
import { ref } from 'vue';
import ChampionCard from '../components/ChampionCard.vue';

const champions = ref([]);


const versionRes = await axios.get(
    "https://ddragon.leagueoflegends.com/api/versions.json"
);

const version = versionRes.data[0];


const riotRes = await axios.get(
    "https://ddragon.leagueoflegends.com/cdn/" + version + "/data/en_US/champion.json"
);


const extraRes = await axios.get(
    "https://gist.githubusercontent.com/Kerrders/0067d88dfd982c272e20dcb496f4dbc7/raw/champions.json"
);

champions.value = Object.values(riotRes.data.data).map(champion => {
    const extra = extraRes.data.find(item => item.id === champion.id) || {};

    return {
        ...champion,
        ...extra
    };
});

champions.value.sort((a, b) => a.name.localeCompare(b.name));
</script>
<template>
    <div class="columns is-multiline">
        <div class="column is-one-quarter" v-for="champion in champions" :key="champion.id">
            <ChampionCard :champion="champion" />
        </div>
    </div>
</template>
