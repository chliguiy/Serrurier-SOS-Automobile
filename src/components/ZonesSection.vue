<template>
  <section id="zones" class="zones">
    <div class="container">
      <div class="section-header">
        <div class="tag">Couverture</div>
        <h2 class="section-title">Serrurier SOS Urgent — Zones d'intervention Bruxelles</h2>
        <p class="section-desc">
          Serrurier SOS rapide disponible 24h/24 dans toutes les communes de Bruxelles-Capitale
          et ses environs. Urgence clés &amp; serrures — intervention rapide garantie.
        </p>
      </div>

      <div class="zones-grid">
        <div class="zone-column">
          <h3>🏛️ Bruxelles-Capitale (19 communes)</h3>
          <ul>
            <li v-for="c in bruxelles" :key="c">
              <span class="pin">📍</span>
              <span>Serrurier <strong>{{ c }}</strong></span>
            </li>
          </ul>
        </div>
        <div class="zone-column">
          <h3>🌍 Périphérie & Brabant Wallon</h3>
          <ul>
            <li v-for="c in peripherie" :key="c">
              <span class="pin">📍</span>
              <span>Serrurier <strong>{{ c }}</strong></span>
            </li>
          </ul>
        </div>
      </div>

      <div class="seo-text">
        <h3>Serrurier SOS Urgent Bruxelles — Clés Rapides 24h/24 et 7j/7</h3>
        <p>
          Notre service de <strong>serrurerie SOS urgente</strong> couvre l'ensemble de la
          <strong>Région de Bruxelles-Capitale</strong> et ses communes environnantes.
          Que vous soyez à <strong>Anderlecht</strong>, <strong>Ixelles</strong>,
          <strong>Schaerbeek</strong>, <strong>Molenbeek</strong> ou dans n'importe quelle
          autre commune bruxelloise, notre serrurier SOS se déplace <strong>rapidement</strong>
          pour résoudre votre urgence de serrurerie ou de clés.
        </p>
        <p>
          Pour toute <strong>urgence serrurier rapide</strong> à Bruxelles — SOS ouverture de porte,
          clé perdue urgente, serrure bloquée ou dépannage rapide après effraction — contactez-nous au
          <a href="tel:+32465352138"><strong>0465 35 21 38</strong></a> ou via WhatsApp SOS.
          Intervention rapide 24 heures sur 24, 7 jours sur 7, dimanches et jours fériés inclus.
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
const bruxelles = [
  'Anderlecht', 'Auderghem', 'Berchem-Sainte-Agathe', 'Bruxelles (Centre)',
  'Etterbeek', 'Evere', 'Forest', 'Ganshoren', 'Ixelles', 'Jette',
  'Koekelberg', 'Laeken', 'Molenbeek-Saint-Jean', 'Saint-Gilles',
  'Saint-Josse-ten-Noode', 'Schaerbeek', 'Uccle', 'Woluwe-Saint-Lambert',
  'Woluwe-Saint-Pierre',
]

const peripherie = [
  'Waterloo', 'La Hulpe', 'Rixensart', 'Ottignies', 'Wavre',
  'Nivelles', 'Tubize', 'Halle', 'Vilvorde', 'Zaventem',
  'Kraainem', 'Wezembeek-Oppem', 'Tervuren', 'Overijse', 'Rhode-Saint-Genèse',
]
</script>

<style scoped>
.zones {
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
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.7;
}

.zones-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  margin-bottom: 3rem;
}

.zone-column {
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.15);
  border-radius: 12px;
  padding: 1.8rem;
}

.zone-column h3 {
  font-size: 1rem;
  font-weight: 700;
  color: var(--primary);
  margin-bottom: 1.2rem;
  padding-bottom: 0.8rem;
  border-bottom: 1px solid rgba(212,160,23,0.15);
}

.zone-column ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.zone-column ul li {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.88rem;
  color: var(--text-light);
  padding: 4px 0;
  border-bottom: 1px solid rgba(255,255,255,0.04);
  transition: color 0.2s;
}

.zone-column ul li:hover {
  color: var(--white);
}

.pin {
  font-size: 0.75rem;
  flex-shrink: 0;
}

.zone-column ul li strong {
  color: var(--white);
}

.seo-text {
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.15);
  border-radius: 12px;
  padding: 2rem;
}

.seo-text h3 {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 1rem;
}

.seo-text p {
  color: var(--text-light);
  font-size: 0.95rem;
  line-height: 1.8;
  margin-bottom: 0.8rem;
}

.seo-text p:last-child {
  margin-bottom: 0;
}

.seo-text a {
  color: var(--primary);
  text-decoration: none;
}

.seo-text strong {
  color: var(--white);
}

@media (max-width: 700px) {
  .zones-grid {
    grid-template-columns: 1fr;
  }
}
</style>
