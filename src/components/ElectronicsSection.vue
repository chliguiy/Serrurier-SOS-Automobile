<template>
  <section id="electronique" class="electronics">
    <div class="container">
      <div class="section-header">
        <div class="tag">Spécialité</div>
        <h2 class="section-title">Électronique & Calculateurs</h2>
        <p class="section-desc">Solutions avancées pour l'électronique embarquée de votre véhicule</p>
      </div>

      <div class="elec-grid">
        <div v-for="service in services" :key="service.title" class="elec-card">
          <div class="elec-icon">{{ service.icon }}</div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.desc }}</p>
          <div class="elec-features">
            <span v-for="f in service.features" :key="f" class="feature-badge">{{ f }}</span>
          </div>
        </div>
      </div>

      <div class="elec-banner">
        <div class="banner-content">
          <div class="banner-icon">⚠️</div>
          <div>
            <h3>Problème avec votre calculateur ou immobiliseur ?</h3>
            <p>Ne prenez pas de risques avec des solutions non certifiées. Contactez notre expert.</p>
          </div>
        </div>
        <a href="tel:+32465647118" class="btn btn-primary">📞 Appeler l'expert</a>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    icon: '💻',
    title: 'Programmation calculateurs',
    desc: 'Nous programmons et remplaçons les calculateurs moteur (ECU), BSI, BSM et autres modules électroniques. Service professionnel avec matériel de dernière génération.',
    features: ['ECU / Moteur', 'BSI / BSM', 'ABS', 'Airbag', 'Boîte auto', 'Tableau de bord'],
  },
  {
    icon: '🔍',
    title: 'Diagnostic électronique',
    desc: 'Lecture et effacement des codes défauts, diagnostic complet du système électronique embarqué. Identification précise des pannes pour une intervention ciblée.',
    features: ['Lecture codes OBD', 'Effacement défauts', 'Paramétrage', 'Toutes marques', 'Diagnostic complet'],
  },
]
</script>

<style scoped>
.electronics {
  background: var(--dark);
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

.elec-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.elec-card {
  background: var(--gray);
  border: 1px solid rgba(212,160,23,0.2);
  border-radius: 12px;
  padding: 2rem;
  transition: all 0.3s;
}

.elec-card:hover {
  border-color: var(--primary);
  box-shadow: 0 8px 30px rgba(212,160,23,0.15);
  transform: translateY(-4px);
}

.elec-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.elec-card h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 0.8rem;
}

.elec-card p {
  color: var(--text-light);
  font-size: 0.95rem;
  line-height: 1.7;
  margin-bottom: 1.5rem;
}

.elec-features {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.feature-badge {
  background: rgba(212,160,23,0.1);
  border: 1px solid rgba(212,160,23,0.3);
  color: var(--primary);
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
}

.elec-banner {
  background: linear-gradient(135deg, rgba(212,160,23,0.12), rgba(212,160,23,0.05));
  border: 1px solid rgba(212,160,23,0.3);
  border-radius: 12px;
  padding: 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  flex-wrap: wrap;
}

.banner-content {
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.banner-icon {
  font-size: 2.5rem;
  flex-shrink: 0;
}

.elec-banner h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 0.3rem;
}

.elec-banner p {
  color: var(--text-light);
  font-size: 0.9rem;
}

@media (max-width: 600px) {
  .elec-banner {
    flex-direction: column;
    text-align: center;
  }

  .banner-content {
    flex-direction: column;
    text-align: center;
  }
}
</style>
