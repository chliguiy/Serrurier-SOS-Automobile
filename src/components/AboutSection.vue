<template>
  <section id="apropos" class="about">
    <div class="container">
      <div class="about-grid">
        <div class="about-text">
          <div class="tag">À propos</div>
          <h2 class="section-title">Serrurier SOS<br><span>Automobile & Maison</span></h2>
          <p>
            Besoin d'un serrurier en urgence ? Nous intervenons rapidement pour tous vos
            dépannages de serrurerie automobile et maison. Disponible <strong>24h/24 et 7j/7</strong>,
            notre service en ligne vous accompagne à tout moment, de jour comme de nuit.
          </p>
          <p>
            Nous proposons des solutions efficaces pour l'ouverture de portes, clés perdues ou
            cassées, serrure bloquée, remplacement de serrure, dépannage après effraction, ainsi
            que l'ouverture de véhicules toutes marques.
          </p>
          <p>
            Notre priorité : une intervention rapide, un travail soigné et un service fiable.
            Contactez-nous dès maintenant pour une assistance immédiate à domicile, sur votre
            lieu de travail ou près de votre véhicule.
          </p>
          <div class="about-features">
            <div v-for="f in features" :key="f.label" class="feature">
              <span class="feature-icon">{{ f.icon }}</span>
              <div>
                <strong>{{ f.label }}</strong>
                <p>{{ f.desc }}</p>
              </div>
            </div>
          </div>
        </div>

        <div class="about-card">
          <div class="card-inner">
            <div class="card-icon">🔑</div>
            <h3>Contact & Urgence</h3>
            <ul>
              <li v-for="item in cardItems" :key="item">{{ item }}</li>
            </ul>
            <a href="tel:+32465352138" class="btn btn-primary" style="width:100%;justify-content:center;margin-top:1.5rem;">
              📞 0465 35 21 38
            </a>
            <a href="https://wa.me/32465352138" target="_blank" class="btn btn-whatsapp" style="width:100%;justify-content:center;margin-top:0.8rem;">
              💬 WhatsApp
            </a>
          </div>
          <div class="zone-badge">Service disponible 24h/24 et 7j/7</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const features = [
  { icon: '⚡', label: 'Intervention rapide', desc: 'Nous arrivons vite, peu importe l\'heure' },
  { icon: '🏠', label: 'Domicile & véhicule', desc: 'Maison, lieu de travail ou parking' },
  { icon: '🔧', label: 'Travail soigné', desc: 'Ouverture sans casse, serrurerie propre' },
]

const cardItems = [
  '✓ Serrurerie automobile',
  '✓ Serrurerie maison',
  '✓ Ouverture sans casse',
  '✓ Clés perdues / cassées',
  '✓ Remplacement serrure',
  '✓ Dépannage après effraction',
]
</script>

<style scoped>
.about {
  background: var(--dark);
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
  font-size: clamp(1.6rem, 3vw, 2.4rem);
  font-weight: 700;
  color: var(--white);
  margin-bottom: 1.2rem;
  line-height: 1.3;
}

.section-title span {
  color: var(--primary);
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 4rem;
  align-items: start;
}

.about-text p {
  color: var(--text-light);
  margin-bottom: 1rem;
  font-size: 1rem;
  line-height: 1.8;
}

.about-text p strong {
  color: var(--primary);
}

.about-features {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  margin-top: 2rem;
}

.feature {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.feature-icon {
  font-size: 1.8rem;
  flex-shrink: 0;
}

.feature strong {
  display: block;
  color: var(--white);
  font-size: 1rem;
  margin-bottom: 2px;
}

.feature p {
  color: var(--text-light);
  font-size: 0.9rem;
  margin: 0;
}

.about-card {
  position: sticky;
  top: 90px;
}

.card-inner {
  background: var(--gray);
  border: 1px solid rgba(212,160,23,0.25);
  border-radius: 12px;
  padding: 2rem;
}

.card-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.card-inner h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 1.2rem;
}

.card-inner ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.card-inner ul li {
  color: var(--text-light);
  font-size: 0.92rem;
  padding: 6px 0;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}

.zone-badge {
  margin-top: 1rem;
  background: rgba(212,160,23,0.1);
  border: 1px solid rgba(212,160,23,0.3);
  border-radius: 8px;
  padding: 10px 16px;
  color: var(--primary);
  font-size: 0.85rem;
  text-align: center;
  font-weight: 600;
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
  }
  .about-card {
    position: static;
  }
}
</style>
