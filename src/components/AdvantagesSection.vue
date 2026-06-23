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
    title: 'Intervention rapide',
    desc: 'Nous arrivons vite, peu importe l\'heure. Notre priorité est de vous dépanner le plus rapidement possible.',
  },
  {
    icon: '🕐',
    title: 'Disponible 24h/24 7j/7',
    desc: 'Urgence le dimanche ? La nuit ? Nous sommes disponibles à tout moment pour vous aider.',
  },
  {
    icon: '🔨',
    title: 'Travail soigné',
    desc: 'Ouverture sans casse garantie. Nous intervenons proprement, sans endommager vos portes ni vos véhicules.',
  },
  {
    icon: '🏠',
    title: 'Auto & Maison',
    desc: 'Un seul prestataire pour vos serrureries automobile et résidentielle. Service complet et polyvalent.',
  },
  {
    icon: '🚗',
    title: 'Service mobile',
    desc: 'Nous venons directement à vous — domicile, lieu de travail ou près de votre véhicule, partout.',
  },
  {
    icon: '💎',
    title: 'Service fiable',
    desc: 'Sérieux, ponctuel et professionnel. Nous vous accompagnons du premier appel jusqu\'à la résolution.',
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
