
<script setup>
import axios from 'axios';
import { ref, onMounted, computed } from 'vue';
import ChampionCard from '../components/ChampionCard.vue';
import extraChampions from '../components/champions.json';

const champions = ref([]);
const search = ref('');
const loading = ref(true);
const error = ref('');

const filteredChampions = computed(() => {
    return champions.value.filter(champion =>
        champion.name.toLowerCase().includes(search.value.toLowerCase())
    );
});

onMounted(async () => {
    try {
        const versionRes = await axios.get(
            'https://ddragon.leagueoflegends.com/api/versions.json'
        );

        const version = versionRes.data[0];

        const riotRes = await axios.get(
            `https://ddragon.leagueoflegends.com/cdn/${version}/data/en_US/champion.json`
        );

        if (!Array.isArray(extraChampions)) {
            throw new Error('champions.json must contain an array.');
        }

        champions.value = Object.values(riotRes.data.data).map(champion => {
            const extra = extraChampions.find(
                item => item.id === champion.id
            ) || {};

            return {
                ...champion,
                ...extra
            };
        });

        champions.value.sort((a, b) => a.name.localeCompare(b.name));

    } catch (err) {
        console.error(err);
        error.value = 'Champions could not be loaded.';
    } finally {
        loading.value = false;
    }
});
</script>

<template>
    <section class="section">
        <div class="container">
            <h1 class="title">League of Legends Champions</h1>

            <div class="field">
                <label class="label">Search champion</label>
                <div class="control">
                    <input
                        class="input"
                        type="text"
                        v-model="search"
                        placeholder="Enter champion name..."
                    />
                </div>
            </div>

            <div v-if="loading" class="notification is-info">
                Loading champions...
            </div>

            <div v-else-if="error" class="notification is-danger">
                {{ error }}
            </div>

            <div v-else class="columns is-multiline">
                <div
                    class="column is-one-quarter"
                    v-for="champion in filteredChampions"
                    :key="champion.id"
                >
                    <ChampionCard :champion="champion" />
                </div>
            </div>
        </div>
    </section>
</template>
