<script setup>
const props =defineProps(['champion']);

const splash = "https://ddragon.leagueoflegends.com/cdn/img/champion/splash/" + props.champion.id + "_0.jpg";
</script>
<template>
    <div class="card">
        <header class="card-header">
            <p class="card-header-title">{{ champion.name }}</p>
        </header>
        <div class="card-image">
            <figure class="image is-4by3">
                <img :src="splash" alt="Placeholder image" />
            </figure>
        </div>
        <div class="card-content">
            <div class="content">
                <table>
                    <tbody>
                        <tr>
                            <th>name</th>
                            <td>{{ champion.name }}</td>
                        </tr>
                        <tr>
                            <th>title</th>
                            <td>{{ champion.title }}</td>
                        </tr>
                        <tr>
                            <th>genre</th>
                            <td>{{ champion.genre }}</td>
                        </tr>
                        <tr>
                            <th>region</th>
                            <td>{{ champion.region }}</td>
                        </tr>
                        <tr>
                            <th>gender</th>
                            <td>{{ champion.gender }}</td>
                        </tr>
                        <tr>
                            <th>attackType</th>
                            <td>{{ champion.attackType}}</td>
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
 