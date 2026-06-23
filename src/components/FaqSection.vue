<template>
  <section id="faq" class="faq">
    <div class="container">
      <div class="section-header">
        <div class="tag">FAQ</div>
        <h2 class="section-title">Questions fréquentes</h2>
        <p class="section-desc">Tout ce que vous devez savoir sur notre service de serrurerie à Bruxelles</p>
      </div>

      <div class="faq-list">
        <div
          v-for="(item, i) in faqs"
          :key="i"
          class="faq-item"
          :class="{ open: openIndex === i }"
          @click="toggle(i)"
        >
          <div class="faq-question">
            <h3>{{ item.q }}</h3>
            <span class="faq-icon">{{ openIndex === i ? '−' : '+' }}</span>
          </div>
          <div class="faq-answer" :style="openIndex === i ? { maxHeight: '400px' } : { maxHeight: '0' }">
            <p>{{ item.a }}</p>
          </div>
        </div>
      </div>

      <div class="faq-cta">
        <p>Votre question n'est pas ici ?</p>
        <div class="faq-cta-btns">
          <a href="tel:+32465352138" class="btn btn-primary">📞 Appelez-nous</a>
          <a href="https://wa.me/32465352138" target="_blank" class="btn btn-whatsapp">💬 WhatsApp</a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const openIndex = ref(0)

function toggle(i) {
  openIndex.value = openIndex.value === i ? null : i
}

const faqs = [
  {
    q: "Quel est le délai d'intervention d'un serrurier à Bruxelles ?",
    a: "Notre serrurier intervient en urgence à Bruxelles et dans toutes les communes du Grand Bruxelles. Le délai moyen d'intervention est de 20 à 30 minutes selon votre localisation. Nous sommes disponibles 24h/24 et 7j/7, week-ends et jours fériés inclus.",
  },
  {
    q: "Ouvrez-vous une porte sans casser la serrure ?",
    a: "Oui, notre technicien utilise des techniques d'ouverture non destructives qui permettent d'ouvrir votre porte sans endommager la serrure ni la porte. Dans la très grande majorité des cas, aucun remplacement n'est nécessaire après l'ouverture.",
  },
  {
    q: "Intervenez-vous aussi pour les voitures à Bruxelles ?",
    a: "Oui, nous intervenons pour l'ouverture de véhicules toutes marques (Citroën, Peugeot, Renault, BMW, Mercedes, Volkswagen, Ford, etc.) ainsi que pour les clés perdues ou cassées. Notre service est disponible partout à Bruxelles et en Belgique.",
  },
  {
    q: "Travaillez-vous la nuit et le week-end ?",
    a: "Absolument. Notre service est disponible 24 heures sur 24, 7 jours sur 7, y compris les nuits, les week-ends et les jours fériés belges. Il suffit d'appeler le 0465 35 21 38 ou de nous envoyer un message WhatsApp.",
  },
  {
    q: "Dans quelles communes de Bruxelles intervenez-vous ?",
    a: "Nous intervenons dans toutes les 19 communes de Bruxelles-Capitale : Anderlecht, Auderghem, Berchem-Sainte-Agathe, Bruxelles, Etterbeek, Evere, Forest, Ganshoren, Ixelles, Jette, Koekelberg, Molenbeek-Saint-Jean, Saint-Gilles, Saint-Josse-ten-Noode, Schaerbeek, Uccle, Woluwe-Saint-Lambert, Woluwe-Saint-Pierre, ainsi que les environs.",
  },
  {
    q: "Que faire en cas d'effraction à mon domicile à Bruxelles ?",
    a: "En cas d'effraction, appelez d'abord la police (101 en Belgique), puis contactez-nous au 0465 35 21 38. Nous interviendrons en urgence pour sécuriser votre habitation et remplacer la serrure endommagée. Nous pouvons vous fournir un rapport d'intervention pour votre assurance.",
  },
]
</script>

<style scoped>
.faq {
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

.faq-list {
  max-width: 800px;
  margin: 0 auto 3rem;
  display: flex;
  flex-direction: column;
  gap: 0;
}

.faq-item {
  border-bottom: 1px solid rgba(212,160,23,0.15);
  cursor: pointer;
  transition: background 0.2s;
}

.faq-item:first-child {
  border-top: 1px solid rgba(212,160,23,0.15);
}

.faq-item:hover {
  background: rgba(212,160,23,0.03);
}

.faq-item.open {
  background: rgba(212,160,23,0.05);
}

.faq-question {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.2rem 1.5rem;
}

.faq-question h3 {
  font-size: 1rem;
  font-weight: 600;
  color: var(--white);
  line-height: 1.5;
  margin: 0;
}

.faq-item.open .faq-question h3 {
  color: var(--primary);
}

.faq-icon {
  color: var(--primary);
  font-size: 1.4rem;
  font-weight: 300;
  flex-shrink: 0;
  width: 24px;
  text-align: center;
  line-height: 1;
}

.faq-answer {
  overflow: hidden;
  transition: max-height 0.35s ease;
}

.faq-answer p {
  padding: 0 1.5rem 1.4rem;
  color: var(--text-light);
  font-size: 0.95rem;
  line-height: 1.8;
  margin: 0;
}

.faq-cta {
  text-align: center;
}

.faq-cta p {
  color: var(--text-light);
  margin-bottom: 1.2rem;
  font-size: 1rem;
}

.faq-cta-btns {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}
</style>
