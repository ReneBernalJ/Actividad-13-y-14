<script setup>
import { ref } from 'vue';
import axios from 'axios';

// Variables para guardar la información
const pokemonName = ref('');
const pokemon = ref(null);
const errorMessage = ref('');

// Función que se ejecuta al darle clic al botón
const obtenerPokemon = async () => {
  // Si el input está vacío, no hacemos nada
  if (!pokemonName.value) return;

  // Limpiamos los datos anteriores antes de buscar
  pokemon.value = null;
  errorMessage.value = '';

  try {
    // La PokeAPI siempre necesita el nombre en minúsculas
    const response = await axios.get(`https://pokeapi.co/api/v2/pokemon/${pokemonName.value.toLowerCase()}`);
    pokemon.value = response.data;
  } catch (error) {
    // Si la API no encuentra al Pokémon (Error 404), mostramos el mensaje
    errorMessage.value = 'Pokémon no encontrado. Revisa que el nombre esté bien escrito.';
    console.error(error);
  }
};
</script>

<template>
  <main style="font-family: Arial, sans-serif; text-align: center; margin-top: 50px;">
    <h1>Pokédex Tecmilenio</h1>
    
    <div style="margin-bottom: 20px;">
      <input 
        v-model="pokemonName" 
        type="text" 
        placeholder="Nombre del Pokémon" 
        @keyup.enter="obtenerPokemon"
        style="padding: 10px; font-size: 16px; margin-right: 10px; width: 250px; border-radius: 5px; border: 1px solid #ccc;"
      />
      <button 
        @click="obtenerPokemon" 
        style="padding: 10px 20px; font-size: 16px; cursor: pointer; border-radius: 5px; background-color: #4CAF50; color: white; border: none;">
        Buscar
      </button>
    </div>

    <div v-if="errorMessage" style="color: red; margin-top: 20px;">
      <h2>{{ errorMessage }}</h2>
    </div>

    <div v-if="pokemon" style="margin-top: 30px; display: flex; flex-direction: column; align-items: center;">
      <h2 style="text-transform: capitalize; font-size: 36px; margin: 0;">{{ pokemon.name }}</h2>
      
      <img 
        :src="pokemon.sprites.other['official-artwork'].front_default" 
        :alt="pokemon.name" 
        style="width: 300px; height: 300px; margin-top: 10px;"
      />
      
      <audio controls :src="pokemon.cries.latest" style="margin-top: 20px;"></audio>
    </div>
  </main>
</template>

<style scoped>
/* Aquí podrías agregar más estilos si quieres, pero con los de arriba es suficiente */
</style>