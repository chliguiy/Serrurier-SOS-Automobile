<template>
  <section id="accueil" class="hero">
    <div class="hero-bg"></div>
    <div class="container hero-content">
      <div class="hero-badge">🚨 Service en ligne 24h/24 et 7j/7</div>
      <h1>Serrurier SOS<br><span class="highlight">Automobile & Maison</span></h1>
      <p class="hero-subtitle">
        Besoin d'un serrurier en urgence ? Nous intervenons rapidement pour tous vos dépannages
        de serrurerie automobile et maison, de jour comme de nuit.
      </p>

      <div class="hero-btns">
        <a href="tel:+32465352138" class="btn btn-primary">
          📞 0465 35 21 38
        </a>
        <a href="https://wa.me/32465352138" target="_blank" class="btn btn-whatsapp">
          💬 WhatsApp
        </a>
      </div>

      <div class="hero-services">
        <div class="service-grid">
          <div v-for="service in services" :key="service" class="service-item">
            <span class="check">✓</span> {{ service }}
          </div>
        </div>
      </div>

      <div class="hero-stats">
        <div v-for="stat in stats" :key="stat.label" class="stat-item">
          <span class="stat-number">{{ stat.number }}</span>
          <span class="stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>
    <div class="scroll-indicator">↓</div>
  </section>
</template>

<script setup>
const services = [
  'Ouverture de portes',
  'Clés perdues ou cassées',
  'Serrure bloquée',
  'Remplacement de serrure',
  'Dépannage après effraction',
  'Ouverture de véhicules toutes marques',
]

const stats = [
  { number: '24h/24', label: 'Disponible' },
  { number: '7j/7', label: 'Toute la semaine' },
  { number: 'Rapide', label: 'Intervention' },
  { number: '100%', label: 'Mobile' },
]
</script>

<style scoped>
.hero {
  min-height: 100vh;
  position: relative;
  display: flex;
  align-items: center;
  padding: 100px 0 60px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse at 20% 50%, rgba(212,160,23,0.12) 0%, transparent 60%),
    radial-gradient(ellipse at 80% 20%, rgba(212,160,23,0.06) 0%, transparent 50%),
    linear-gradient(135deg, #0f0f0f 0%, #1a1a1a 100%);
  z-index: 0;
}

.hero-bg::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image:
    repeating-linear-gradient(0deg, transparent, transparent 40px, rgba(212,160,23,0.03) 40px, rgba(212,160,23,0.03) 41px),
    repeating-linear-gradient(90deg, transparent, transparent 40px, rgba(212,160,23,0.03) 40px, rgba(212,160,23,0.03) 41px);
}

.hero-content {
  position: relative;
  z-index: 1;
}

.hero-badge {
  display: inline-block;
  background: rgba(212,160,23,0.15);
  border: 1px solid rgba(212,160,23,0.4);
  color: var(--primary);
  padding: 6px 16px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 1px;
  margin-bottom: 1.5rem;
}

h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 800;
  line-height: 1.2;
  margin-bottom: 1.2rem;
  color: var(--white);
}

.highlight {
  color: var(--primary);
}

.hero-subtitle {
  font-size: 1.1rem;
  color: var(--text-light);
  margin-bottom: 2rem;
  max-width: 620px;
  line-height: 1.8;
}

.hero-btns {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 2.5rem;
}

.service-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 0.6rem;
  max-width: 620px;
  margin-bottom: 2.5rem;
}

.service-item {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.95rem;
  color: var(--text-light);
}

.check {
  color: var(--primary);
  font-weight: 700;
  font-size: 1.1rem;
  flex-shrink: 0;
}

.hero-stats {
  display: flex;
  gap: 2.5rem;
  flex-wrap: wrap;
  padding-top: 2rem;
  border-top: 1px solid rgba(212,160,23,0.2);
}

.stat-item {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--primary);
  line-height: 1;
}

.stat-label {
  font-size: 0.8rem;
  color: var(--text-light);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  color: var(--primary);
  font-size: 1.4rem;
  animation: bounce 2s infinite;
  z-index: 1;
}

@keyframes bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(8px); }
}

@media (max-width: 600px) {
  .hero-btns { flex-direction: column; }
  .hero-stats { gap: 1.5rem; }
}
</style>
