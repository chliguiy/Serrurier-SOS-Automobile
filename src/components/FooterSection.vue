<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="footer-logo">🔑 Serrurier SOS</div>
          <p class="footer-tagline">Automobile & Maison</p>
          <p>Serrurier d'urgence disponible 24h/24 et 7j/7. Intervention rapide, travail soigné, service fiable.</p>
          <div class="footer-social">
            <a href="tel:+32465352138" class="social-btn phone" title="Appeler">📞</a>
            <a href="https://wa.me/32465352138" target="_blank" class="social-btn wa" title="WhatsApp">💬</a>
            <a href="mailto:Ofakir75@gmail.com" class="social-btn mail" title="Email">✉️</a>
          </div>
        </div>

        <div class="footer-col">
          <h4>Services Auto</h4>
          <ul>
            <li><a href="#services">Ouverture de véhicule</a></li>
            <li><a href="#services">Clé perdue / cassée</a></li>
            <li><a href="#services">Dépannage après effraction</a></li>
            <li><a href="#services">Programmation clé</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Services Maison</h4>
          <ul>
            <li><a href="#maison">Ouverture de porte</a></li>
            <li><a href="#maison">Serrure bloquée</a></li>
            <li><a href="#maison">Remplacement serrure</a></li>
            <li><a href="#maison">Dépannage effraction</a></li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Contact</h4>
          <div class="footer-contact-info">
            <a href="tel:+32465352138" class="footer-phone">📞 0465 35 21 38</a>
            <a href="https://wa.me/32465352138" target="_blank" class="footer-wa">💬 WhatsApp</a>
            <a href="mailto:Ofakir75@gmail.com" class="footer-mail">✉️ Ofakir75@gmail.com</a>
            <p>🕐 Disponible 24h/24 · 7j/7</p>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>© {{ new Date().getFullYear() }} Serrurier SOS — Automobile & Maison · Tous droits réservés</p>
        <p>Urgence : <a href="tel:+32465352138">0465 35 21 38</a></p>
      </div>
    </div>

    <a href="tel:+32465352138" class="floating-call" title="Appeler en urgence">
      📞
    </a>
  </footer>
</template>

<style scoped>
.footer {
  background: #080808;
  border-top: 1px solid rgba(212,160,23,0.2);
  padding: 60px 0 0;
  position: relative;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1.5fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

.footer-logo {
  font-size: 1.4rem;
  font-weight: 800;
  color: var(--primary);
  margin-bottom: 0.2rem;
}

.footer-tagline {
  color: var(--text-light);
  font-size: 0.9rem;
  font-weight: 600;
  margin-bottom: 0.8rem;
  color: var(--primary);
  opacity: 0.7;
}

.footer-brand > p:last-of-type {
  color: var(--text-light);
  font-size: 0.9rem;
  line-height: 1.7;
  margin-bottom: 1.2rem;
}

.footer-social {
  display: flex;
  gap: 0.8rem;
}

.social-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  transition: all 0.2s;
  text-decoration: none;
}

.social-btn.phone {
  background: rgba(212,160,23,0.15);
  border: 1px solid rgba(212,160,23,0.3);
}
.social-btn.phone:hover { background: var(--primary); }

.social-btn.wa {
  background: rgba(37,211,102,0.1);
  border: 1px solid rgba(37,211,102,0.3);
}
.social-btn.wa:hover { background: #25d366; }

.social-btn.mail {
  background: rgba(212,160,23,0.08);
  border: 1px solid rgba(212,160,23,0.2);
}
.social-btn.mail:hover { background: rgba(212,160,23,0.3); }

.footer-col h4 {
  color: var(--white);
  font-size: 0.9rem;
  font-weight: 700;
  margin-bottom: 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-col ul {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.footer-col ul li a {
  color: var(--text-light);
  font-size: 0.88rem;
  transition: color 0.2s;
}

.footer-col ul li a:hover { color: var(--primary); }

.footer-contact-info {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
}

.footer-phone {
  color: var(--primary);
  font-size: 1rem;
  font-weight: 700;
  text-decoration: none;
  transition: opacity 0.2s;
}
.footer-phone:hover { opacity: 0.8; }

.footer-wa {
  color: #25d366;
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  transition: opacity 0.2s;
}
.footer-wa:hover { opacity: 0.8; }

.footer-mail {
  color: var(--text-light);
  font-size: 0.88rem;
  text-decoration: none;
  transition: color 0.2s;
}
.footer-mail:hover { color: var(--primary); }

.footer-contact-info p {
  color: var(--text-light);
  font-size: 0.88rem;
}

.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.06);
  padding: 20px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.footer-bottom p {
  color: rgba(255,255,255,0.35);
  font-size: 0.82rem;
}

.footer-bottom a {
  color: var(--primary);
  text-decoration: none;
}

.floating-call {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 58px;
  height: 58px;
  background: var(--primary);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  box-shadow: 0 4px 20px rgba(212,160,23,0.5);
  z-index: 999;
  transition: all 0.3s;
  animation: pulse 2s infinite;
  text-decoration: none;
}

.floating-call:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 30px rgba(212,160,23,0.7);
}

@keyframes pulse {
  0%, 100% { box-shadow: 0 4px 20px rgba(212,160,23,0.5); }
  50% { box-shadow: 0 4px 30px rgba(212,160,23,0.8), 0 0 0 12px rgba(212,160,23,0.08); }
}

@media (max-width: 900px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
  .footer-brand {
    grid-column: 1 / -1;
  }
}

@media (max-width: 500px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>
