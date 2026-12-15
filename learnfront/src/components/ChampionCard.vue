
<script setup>
const props = defineProps(['champion']);

const splash =
    'https://ddragon.leagueoflegends.com/cdn/img/champion/splash/' +
    props.champion.id +
    '_0.jpg';
</script>

<template>
    <div class="card">
        <header class="card-header">
            <p class="card-header-title">
                {{ champion.name }}
            </p>
        </header>

        <div class="card-image">
            <figure class="image is-4by3">
                <img :src="splash" :alt="champion.name" />
            </figure>
        </div>

        <div class="card-content">
            <div class="content">
                <table class="table is-fullwidth">
                    <tbody>
                        <tr>
                            <th>Title</th>
                            <td>{{ champion.title }}</td>
                        </tr>
                        <tr>
                            <th>Role</th>
                            <td>{{ champion.genre || 'Unknown' }}</td>
                        </tr>
                        <tr>
                            <th>Gender</th>
                            <td>{{ champion.gender || 'Unknown' }}</td>
                        </tr>
                        <tr>
                            <th>Region</th>
                            <td>{{ champion.region || 'Unknown' }}</td>
                        </tr>
                        <tr>
                            <th>Lane</th>
                            <td>{{ champion.lane || 'Unknown' }}</td>
                        </tr>
                        <tr>
                            <th>Release year</th>
                            <td>{{ champion.releaseDate || 'Unknown' }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</template>

<style scoped>
.card {
    height: 100%;
}
</style>
