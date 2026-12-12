# raia-tech.fr — landing de Raia

Site vitrine de Raia, publié par GitHub Pages sur raia-tech.fr (depuis le 12/12/2026 ; avant : page d'attente, gardée dans l'historique Git).

- `index.html` : la page entière (styles, scripts et pages légales inclus). Source de travail : la « copie de test » sur claude.ai.
- `images/` : captures du logiciel (exemples, données fictives).
- `mail/` : icônes PNG du mail de confirmation de la liste d'attente (lues par la fonction Supabase `demande-invitation`, secret `ICONES_URL`). Ne pas renommer.
- `polices/` : Inter et Instrument Serif (licence OFL-1.1), hébergées ici pour qu'aucune donnée ne parte chez Google.
- `CNAME` : indique à GitHub Pages le nom de domaine raia-tech.fr.

Ce que la page envoie :
- « Demander une invitation » → fonction Supabase `demande-invitation` (anti-robot Cloudflare Turnstile, table `liste_attente`, 2 mails Resend).
- Recherche d'entreprise → API Recherche d'entreprises (gouvernement, gratuite).
- « Envoyer un message » (Contact) : pas encore branché, le site le dit après un clic (à brancher en SP1 - E10.3).

Aucun cookie de suivi, aucune mesure d'audience.
