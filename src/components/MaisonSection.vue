<template>
  <section id="maison" class="maison">
    <div class="container">
      <div class="section-header">
        <div class="tag">Maison & Bureau</div>
        <h2 class="section-title">Services Maison 🏠</h2>
        <p class="section-desc">Serrurerie résidentielle et professionnelle — intervention immédiate 24h/24</p>
      </div>

      <div class="maison-grid">
        <div v-for="service in services" :key="service.title" class="maison-card">
          <div class="maison-icon">{{ service.icon }}</div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.desc }}</p>
          <ul>
            <li v-for="item in service.items" :key="item">{{ item }}</li>
          </ul>
          <a href="tel:+32465352138" class="service-cta">Appeler maintenant →</a>
        </div>
      </div>

      <div class="urgence-banner">
        <div class="urgence-left">
          <span class="urgence-icon">🚨</span>
          <div>
            <h3>Urgence serrurerie 24h/24 ?</h3>
            <p>Appelez-nous ou envoyez un message WhatsApp — nous répondons immédiatement.</p>
          </div>
        </div>
        <div class="urgence-btns">
          <a href="tel:+32465352138" class="btn btn-primary">📞 0465 35 21 38</a>
          <a href="https://wa.me/32465352138" target="_blank" class="btn btn-whatsapp">💬 WhatsApp</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  {
    icon: '🚪',
    title: 'Ouverture de porte',
    desc: 'Clé oubliée, clé cassée dans la serrure, porte claquée ? Nous ouvrons votre porte sans dommage, rapidement et proprement.',
    items: [
      'Ouverture non destructive',
      'Appartement, maison, bureau',
      'Clé cassée dans la serrure',
      'Porte claquée',
    ],
  },
  {
    icon: '🔒',
    title: 'Serrure bloquée',
    desc: 'Votre serrure ne tourne plus ? Clé qui ne rentre plus ? Nous diagnostiquons et réparons votre serrure sur place.',
    items: [
      'Diagnostic serrure',
      'Déblocage serrure grippée',
      'Réparation cylindre',
      'Toutes marques de serrures',
    ],
  },
  {
    icon: '🔧',
    title: 'Remplacement de serrure',
    desc: 'Serrure usée, vieille ou peu sécurisée ? Nous remplaçons votre serrure par un modèle moderne et sécurisé.',
    items: [
      'Remplacement cylindre',
      'Serrure multipoints',
      'Serrure blindée',
      'Conseil sécurité',
    ],
  },
  {
    icon: '🛡️',
    title: 'Dépannage après effraction',
    desc: 'Vous avez subi une effraction ? Nous intervenons en urgence pour sécuriser votre domicile et remplacer la serrure endommagée.',
    items: [
      'Sécurisation immédiate',
      'Remplacement serrure forcée',
      'Porte endommagée',
      'Rapport pour assurance',
    ],
  },
]
</script>

<style scoped>
.maison {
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

.maison-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.maison-card {
  background: var(--gray);
  border: 1px solid rgba(212,160,23,0.15);
  border-radius: 12px;
  padding: 1.8rem;
  transition: all 0.3s;
}

.maison-card:hover {
  border-color: rgba(212,160,23,0.5);
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(212,160,23,0.1);
}

.maison-icon {
  font-size: 2.8rem;
  margin-bottom: 1rem;
}

.maison-card h3 {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 0.7rem;
}

.maison-card p {
  color: var(--text-light);
  font-size: 0.9rem;
  line-height: 1.7;
  margin-bottom: 1rem;
}

.maison-card ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin-bottom: 1.2rem;
}

.maison-card ul li {
  color: var(--text-light);
  font-size: 0.88rem;
  padding-left: 1.2rem;
  position: relative;
}

.maison-card ul li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--primary);
  font-weight: 700;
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

.urgence-banner {
  background: linear-gradient(135deg, rgba(212,160,23,0.12), rgba(212,160,23,0.04));
  border: 1px solid rgba(212,160,23,0.35);
  border-radius: 12px;
  padding: 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  flex-wrap: wrap;
}

.urgence-left {
  display: flex;
  align-items: center;
  gap: 1.2rem;
}

.urgence-icon {
  font-size: 2.5rem;
  flex-shrink: 0;
}

.urgence-banner h3 {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 0.3rem;
}

.urgence-banner p {
  color: var(--text-light);
  font-size: 0.9rem;
}

.urgence-btns {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

@media (max-width: 700px) {
  .urgence-banner {
    flex-direction: column;
    text-align: center;
  }
  .urgence-left {
    flex-direction: column;
    text-align: center;
  }
  .urgence-btns {
    width: 100%;
    justify-content: center;
  }
}
</style>
