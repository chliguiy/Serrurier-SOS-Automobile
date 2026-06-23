<template>
  <section id="contact" class="contact">
    <div class="container">
      <div class="contact-grid">
        <div class="contact-info">
          <div class="tag">Contact</div>
          <h2 class="section-title">Contactez-nous</h2>
          <p>Besoin d'une intervention urgente ou d'un devis ? Contactez-nous directement par téléphone, WhatsApp ou via le formulaire.</p>

          <div class="contact-cards">
            <a href="tel:+32465352138" class="contact-card">
              <span class="contact-card-icon">📞</span>
              <div>
                <strong>Téléphone</strong>
                <span>0465 35 21 38</span>
              </div>
            </a>
            <a href="https://wa.me/32465352138" target="_blank" class="contact-card whatsapp">
              <span class="contact-card-icon">💬</span>
              <div>
                <strong>WhatsApp</strong>
                <span>+32 465 35 21 38</span>
              </div>
            </a>
            <a href="mailto:Ofakir75@gmail.com" class="contact-card">
              <span class="contact-card-icon">✉️</span>
              <div>
                <strong>Email</strong>
                <span>Ofakir75@gmail.com</span>
              </div>
            </a>
            <div class="contact-card">
              <span class="contact-card-icon">🕐</span>
              <div>
                <strong>Disponibilité</strong>
                <span>24h/24 · 7j/7</span>
              </div>
            </div>
          </div>

          <div class="urgence-note">
            <span>🚨</span>
            <p>Pour toute urgence, appelez directement — nous répondons immédiatement, même la nuit.</p>
          </div>
        </div>

        <div class="contact-form-wrapper">
          <form @submit.prevent="submitForm" class="contact-form">
            <h3>Envoyer un message</h3>

            <div class="form-group">
              <label for="name">Nom *</label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                placeholder="Votre nom"
                required
              />
            </div>

            <div class="form-group">
              <label for="phone">Téléphone *</label>
              <input
                id="phone"
                v-model="form.phone"
                type="tel"
                placeholder="Votre numéro"
                required
              />
            </div>

            <div class="form-group">
              <label for="type">Type de service</label>
              <select id="type" v-model="form.type">
                <option value="">Sélectionnez un service</option>
                <option>Ouverture de porte (maison)</option>
                <option>Ouverture de véhicule</option>
                <option>Clé perdue / cassée</option>
                <option>Serrure bloquée</option>
                <option>Remplacement de serrure</option>
                <option>Dépannage après effraction</option>
                <option>Autre</option>
              </select>
            </div>

            <div class="form-group">
              <label for="message">Message *</label>
              <textarea
                id="message"
                v-model="form.message"
                rows="4"
                placeholder="Décrivez votre problème (marque véhicule, adresse, situation...)"
                required
              ></textarea>
            </div>

            <button type="submit" class="btn btn-primary submit-btn" :disabled="submitted">
              <span v-if="!submitted">📨 Envoyer le message</span>
              <span v-else>✓ Message envoyé !</span>
            </button>

            <p class="form-note">Réponse rapide garantie — même en urgence.</p>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const submitted = ref(false)
const form = reactive({ name: '', phone: '', type: '', message: '' })

function submitForm() {
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
    Object.assign(form, { name: '', phone: '', type: '', message: '' })
  }, 3000)
}
</script>

<style scoped>
.contact {
  background: var(--darker);
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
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
  font-size: clamp(1.8rem, 3vw, 2.4rem);
  font-weight: 700;
  color: var(--white);
  margin-bottom: 1rem;
  line-height: 1.3;
}

.contact-info > p {
  color: var(--text-light);
  font-size: 1rem;
  line-height: 1.7;
  margin-bottom: 1.8rem;
}

.contact-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.contact-card {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.15);
  border-radius: 10px;
  padding: 1rem;
  transition: all 0.2s;
  text-decoration: none;
}

.contact-card:hover {
  border-color: var(--primary);
  background: rgba(212,160,23,0.06);
}

.contact-card.whatsapp:hover {
  border-color: #25d366;
  background: rgba(37,211,102,0.06);
}

.contact-card-icon {
  font-size: 1.8rem;
  flex-shrink: 0;
}

.contact-card strong {
  display: block;
  color: var(--white);
  font-size: 0.82rem;
  margin-bottom: 2px;
}

.contact-card span {
  color: var(--text-light);
  font-size: 0.82rem;
}

.urgence-note {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
  background: rgba(212,160,23,0.08);
  border: 1px solid rgba(212,160,23,0.25);
  border-radius: 8px;
  padding: 1rem;
}

.urgence-note span {
  font-size: 1.3rem;
  flex-shrink: 0;
}

.urgence-note p {
  color: var(--text-light);
  font-size: 0.88rem;
  line-height: 1.5;
  margin: 0;
}

.contact-form-wrapper {
  background: var(--dark);
  border: 1px solid rgba(212,160,23,0.2);
  border-radius: 12px;
  padding: 2rem;
}

.contact-form h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 1.5rem;
}

.form-group {
  margin-bottom: 1.2rem;
}

.form-group label {
  display: block;
  color: var(--text-light);
  font-size: 0.88rem;
  margin-bottom: 0.4rem;
}

.form-group input,
.form-group textarea,
.form-group select {
  width: 100%;
  background: var(--gray);
  border: 1px solid rgba(212,160,23,0.2);
  border-radius: 6px;
  padding: 11px 14px;
  color: var(--white);
  font-size: 0.95rem;
  font-family: inherit;
  transition: border-color 0.2s;
  outline: none;
  resize: vertical;
  appearance: none;
}

.form-group select {
  cursor: pointer;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(212,160,23,0.1);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: rgba(255,255,255,0.3);
}

.form-group select option {
  background: var(--dark);
}

.submit-btn {
  width: 100%;
  justify-content: center;
  margin-bottom: 0.8rem;
}

.submit-btn:disabled {
  background: #25d366;
  cursor: default;
  transform: none;
}

.form-note {
  color: var(--text-light);
  font-size: 0.8rem;
  text-align: center;
}

@media (max-width: 900px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

@media (max-width: 500px) {
  .contact-cards {
    grid-template-columns: 1fr;
  }
}
</style>
