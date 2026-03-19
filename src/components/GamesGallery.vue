<template>
	<div class = "gallery-page">
		<h1>My Favorite Games!</h1>

		<div class = "gallery-grid">
			<div class = "game-card" v-for = "game in games" :key = "game.id">
				<img :src = "`/images/${game.image}`" :alt = "game.title"/>
				<h2>{{ game.title }}</h2>
			</div>
		</div>
	</div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const games = ref([])

onMounted(async () => {
	try {
		const response = await fetch('/data.json')
		games.value = await response.json()
	} catch (error) {
		console.error('Error loading games:', error)
	}
})
</script>

<style scoped>
.gallery-page {
	padding: 30px;
	text-align: center;
	background-color: #f4f4f4;
}
h1 {
	font-size: 2.5rem;
	margin-bottom: 30px;
	color: #222;
}
.gallery-grid {
	display: grid;
	grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
	gap: 20px;
}
.game-card {
	background: white;
	border-radius: 10px;
	padding: 15px;
	box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
.game-card img {
	width: 100%;
	aspect-ratio: 1 /1;
	object-fit: cover;
	border-radius: 8px;
}
.game-card h2 {
	margin-top: 12px;
	font-size: 1.1rem;
	color: #333;
}
</style>