<template>
  <section class="advantages">
    <div class="container">
      <div class="section-header">
        <div class="tag">Pourquoi nous choisir</div>
        <h2 class="section-title">Nos avantages</h2>
      </div>

      <div class="adv-grid">
        <div v-for="adv in advantages" :key="adv.title" class="adv-card">
          <div class="adv-icon">{{ adv.icon }}</div>
          <h3>{{ adv.title }}</h3>
          <p>{{ adv.desc }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const advantages = [
  {
    icon: '⚡',
    title: 'Intervention SOS rapide',
    desc: 'Délai moyen de 20 minutes. Notre serrurier SOS arrive vite, peu importe l\'heure — urgences prioritaires.',
  },
  {
    icon: '🕐',
    title: 'Urgent 24h/24 · 7j/7',
    desc: 'SOS serrurerie le dimanche ? La nuit ? Jours fériés ? Nous répondons à toutes les urgences, tout le temps.',
  },
  {
    icon: '🔑',
    title: 'Clés rapides — toutes marques',
    desc: 'Clé perdue, cassée ou oubliée ? Fabrication et programmation rapide de clé sur place, sans attente.',
  },
  {
    icon: '🏠',
    title: 'SOS Auto & Maison',
    desc: 'Un seul numéro SOS pour vos urgences serrurerie automobile et résidentielle. Disponible 24h/24.',
  },
  {
    icon: '🚗',
    title: 'Service mobile rapide',
    desc: 'Votre serrurier SOS se déplace directement chez vous — domicile, parking ou bord de route.',
  },
  {
    icon: '🛡️',
    title: 'Ouverture sans casse garantie',
    desc: 'Techniques d\'ouverture rapide non destructives. Votre porte et votre serrure restent intactes.',
  },
]
</script>

<style scoped>
.advantages {
  background: var(--darker);
}

.section-header {
  text-align: center;
  margin-bottom: 3rem;
}

.tag {
  display: inline-block;
  color: var(--primary);
  font-size: 0.8rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-bottom: 0.8rem;
}

.section-title {
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  font-weight: 700;
  color: var(--white);
}

.adv-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.adv-card {
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.12);
  border-radius: 12px;
  padding: 1.8rem;
  transition: all 0.3s;
}

.adv-card:hover {
  border-color: rgba(212,160,23,0.4);
  background: rgba(212,160,23,0.04);
  transform: translateY(-4px);
}

.adv-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.adv-card h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 0.6rem;
}

.adv-card p {
  color: var(--text-light);
  font-size: 0.9rem;
  line-height: 1.7;
}
</style>
