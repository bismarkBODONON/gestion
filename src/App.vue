<script setup>
import { ref, computed } from 'vue'

const clients = ref([
  { id: 1, nom: 'Bismark' },
  { id: 2, nom: 'Paul' }
])

const produits = ref([
  { id: 1, nom: 'Chargeur Samsung', prix: 5000 },
  { id: 2, nom: 'Coque Samsung', prix: 3000 }
])

const factures = ref([])

const clientSelectionne = ref('')
const produitSelectionne = ref('')
const quantite = ref(1)

// Produit sélectionné en temps réel (pour afficher le prix)
const produitActuel = computed(() =>
  produits.value.find(p => p.id === produitSelectionne.value)
)

function creerFacture() {
  if (!clientSelectionne.value || !produitSelectionne.value) {
    alert('Choisissez un client et un produit')
    return
  }

  if (quantite.value < 1) {
    alert('La quantité doit être au moins 1')
    return
  }

  const client = clients.value.find(c => c.id === clientSelectionne.value)
  const produit = produits.value.find(p => p.id === produitSelectionne.value)

  factures.value.push({
    id: Date.now(),
    client: client.nom,
    produit: produit.nom,
    quantite: quantite.value,
    total: produit.prix * quantite.value
  })

  // Réinitialiser le formulaire
  clientSelectionne.value = ''
  produitSelectionne.value = ''
  quantite.value = 1
}

function supprimerFacture(id) {
  factures.value = factures.value.filter(f => f.id !== id)
}

function formaterPrix(prix) {
  return prix.toLocaleString('fr-FR') + ' FCFA'
}
</script>

<template>
  <div class="container">
    <h1>Gestion Commerciale</h1>

    <div class="formulaire">
      <!-- :value pour lier l'id, pas le texte -->
      <select v-model="clientSelectionne">
        <option value="">Choisir un client</option>
        <option
          v-for="client in clients"
          :key="client.id"
          :value="client.id"
        >
          {{ client.nom }}
        </option>
      </select>

      <select v-model="produitSelectionne">
        <option value="">Choisir un produit</option>
        <option
          v-for="produit in produits"
          :key="produit.id"
          :value="produit.id"
        >
          {{ produit.nom }} — {{ formaterPrix(produit.prix) }}
        </option>
      </select>

      <input
        type="number"
        v-model.number="quantite"
        min="1"
        placeholder="Qté"
      />

      <!-- Aperçu du total avant création -->
      <span v-if="produitActuel" class="apercu">
        = {{ formaterPrix(produitActuel.prix * quantite) }}
      </span>

      <button @click="creerFacture">Créer Facture</button>
    </div>

    <!-- Message si aucune facture -->
    <p v-if="factures.length === 0" class="vide">
      Aucune facture pour le moment.
    </p>

    <table v-else>
      <tr>
        <th>Client</th>
        <th>Produit</th>
        <th>Quantité</th>
        <th>Total</th>
        <th>Action</th>
      </tr>
      <tr v-for="facture in factures" :key="facture.id">
        <td>{{ facture.client }}</td>
        <td>{{ facture.produit }}</td>
        <td>{{ facture.quantite }}</td>
        <td>{{ formaterPrix(facture.total) }}</td>
        <td>
          <button class="supprimer" @click="supprimerFacture(facture.id)">
            Supprimer
          </button>
        </td>
      </tr>
    </table>
  </div>
</template>
<style>
* {
  box-sizing: border-box;
}

.container {
  width: 900px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #1D9E75;
  font-size: 24px;
  margin-bottom: 24px;
}

.formulaire {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  align-items: flex-end;
  background: #1e1e1e;
  border: 1px solid #333;
  border-radius: 12px;
  padding: 20px;
}

select,
input {
  padding: 10px;
  flex: 1;
  border: 1px solid #444;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  background: #2a2a2a;
  color: #ffffff;
}

select:focus,
input:focus {
  border-color: #1D9E75;
  background: #333;
}

select option {
  background: #2a2a2a;
  color: #ffffff;
}

button {
  padding: 10px 20px;
  cursor: pointer;
  background: #1D9E75;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 500;
  white-space: nowrap;
}

button:hover {
  background: #0F6E56;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: #1e1e1e;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid #333;
}

th {
  background: #252525;
  color: #888;
  padding: 12px 16px;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  text-align: left;
  border-bottom: 1px solid #333;
}

td {
  padding: 12px 16px;
  font-size: 14px;
  color: #e0e0e0;
  border-bottom: 1px solid #2a2a2a;
  text-align: left;
}

tr:last-child td {
  border-bottom: none;
}

tr:hover td {
  background: #252525;
}

.supprimer {
  background: none;
  color: #888;
  border: 1px solid #444;
  border-radius: 6px;
  padding: 5px 12px;
  font-size: 12px;
}

.supprimer:hover {
  background: #3a1a1a;
  border-color: #a32d2d;
  color: #f09595;
}
</style>