<template>
  <section id="services" class="services">
    <div class="container">
      <div class="section-header">
        <div class="tag">Automobile</div>
        <h2 class="section-title">Services Auto 🚗</h2>
        <p class="section-desc">Ouverture et dépannage de véhicules toutes marques, sur place, 24h/24</p>
      </div>

      <div class="services-grid">
        <div v-for="service in services" :key="service.title" class="service-card">
          <div class="service-img-placeholder">
            <span class="service-emoji">{{ service.emoji }}</span>
          </div>
          <div class="service-body">
            <h3>{{ service.title }}</h3>
            <p>{{ service.desc }}</p>
            <ul>
              <li v-for="item in service.items" :key="item">{{ item }}</li>
            </ul>
            <a href="tel:+32465352138" class="service-cta">Appeler maintenant →</a>
          </div>
        </div>
      </div>

      <div class="brands-section">
        <p class="brands-title">Marques prises en charge</p>
        <div class="brands-list">
          <span v-for="brand in brands" :key="brand" class="brand-chip">{{ brand }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    emoji: '🔑',
    title: 'Clés perdues ou cassées',
    desc: 'Vous avez perdu ou cassé vos clés de voiture ? Nous créons une nouvelle clé et la programmons directement sur votre véhicule, sur place.',
    items: [
      'Fabrication de clé toutes marques',
      'Programmation transpondeur',
      'Clé de secours sans clé d\'origine',
      'Duplication rapide sur place',
    ],
  },
  {
    emoji: '🚪',
    title: 'Ouverture de véhicule',
    desc: 'Clé oubliée à l\'intérieur ? Vous êtes bloqué hors de votre véhicule ? Notre technicien ouvre votre voiture sans aucun dommage.',
    items: [
      'Ouverture non destructive',
      'Toutes marques et modèles',
      'Intervention rapide',
      'Disponible 24h/24 7j/7',
    ],
  },
  {
    emoji: '🚨',
    title: 'Dépannage après effraction',
    desc: 'Votre véhicule a été victime d\'une effraction ? Nous intervenons pour sécuriser et réparer votre véhicule rapidement.',
    items: [
      'Remplacement serrure portière',
      'Sécurisation du véhicule',
      'Immobiliseur & antidémarrage',
      'Intervention 24h/24',
    ],
  },
]

const brands = [
  'Citroën', 'Peugeot', 'Renault', 'Volkswagen', 'Ford',
  'BMW', 'Mercedes', 'Audi', 'Hyundai', 'Kia',
  'Toyota', 'Opel', 'Seat', 'Skoda', 'Fiat',
]
</script>

<style scoped>
.services {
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
  margin-bottom: 0.5rem;
}

.section-desc {
  color: var(--text-light);
  font-size: 1rem;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.service-card {
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.15);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.3s, border-color 0.3s, box-shadow 0.3s;
}

.service-card:hover {
  transform: translateY(-6px);
  border-color: rgba(212,160,23,0.5);
  box-shadow: 0 10px 30px rgba(212,160,23,0.1);
}

.service-img-placeholder {
  background: linear-gradient(135deg, #1a1a1a, #2d2d2d);
  height: 140px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-bottom: 1px solid rgba(212,160,23,0.1);
}

.service-emoji {
  font-size: 3.5rem;
}

.service-body {
  padding: 1.5rem;
}

.service-body h3 {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 0.6rem;
}

.service-body p {
  color: var(--text-light);
  font-size: 0.9rem;
  line-height: 1.7;
  margin-bottom: 1rem;
}

.service-body ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-bottom: 1.2rem;
}

.service-body ul li {
  color: var(--text-light);
  font-size: 0.88rem;
  padding-left: 1.2rem;
  position: relative;
}

.service-body ul li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--primary);
  font-size: 0.8rem;
}

.service-cta {
  display: inline-block;
  color: var(--primary);
  font-size: 0.9rem;
  font-weight: 600;
}

.service-cta:hover {
  text-decoration: underline;
}

.brands-section {
  text-align: center;
}

.brands-title {
  color: var(--text-light);
  font-size: 0.9rem;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.brands-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  justify-content: center;
}

.brand-chip {
  background: rgba(212,160,23,0.08);
  border: 1px solid rgba(212,160,23,0.25);
  color: var(--text-light);
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 0.85rem;
  transition: all 0.2s;
}

.brand-chip:hover {
  background: rgba(212,160,23,0.2);
  color: var(--primary);
}
</style>
