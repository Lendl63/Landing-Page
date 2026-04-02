## Phase 1 : Initialisation & Configuration (Jour 1)
​[x] Créer le projet : Exécuter npm create vue@latest (choisir Vue 3 + Vite).
​[x] Installer les dépendances : * npm install tailwindcss postcss autoprefixer ​npm install lucide-vue-next (pour toutes les icônes du JSON).
​[x] Configurer Tailwind : Créer le fichier tailwind.config.js et injecter les couleurs brand-orange, brand-green et brand-yellow.
​[x] Nettoyage : Supprimer les composants d'exemple de Vite (HelloWorld.vue, etc.) pour repartir à zéro.

## Phase 2 : Développement des Composants (Jour 2)
​[ ] Architecture : Créer les fichiers .vue vides dans src/components/ pour chaque module du JSON.
​[ ] Intégration du Hero & Problèmes : Copier le template et la logique de TheHero.vue et ProblemSection.vue.
​[ ] Composant Paiement : Intégrer PaymentModal.vue avec la logique de Teleport pour le pop-up.
​[ ] Interactivité FAQ : Implémenter l'accordéon réactif dans FaqSection.vue en utilisant v-for.
​[ ] Assemblage final : Importer et ordonner tous les composants dans le fichier App.vue.

## Phase 3 : Visuels & Branding (Jour 3)
​[ ] Remplacement des Placeholders : Remplacer les div de "Mockup" par de vraies images .png ou .webp de tes templates.
​[ ] Animations : Ajouter les @keyframes (fadeInUp) dans les balises <style> de chaque composant pour l'effet "premium".
​[ ] Responsive Check : Vérifier que le bouton de paiement MoMo/Orange est facilement cliquable sur mobile.

## Phase 4 : Connexion Ventes & Tunnel (Jour 4)
​[ ] Lien de Paiement : Relier le bouton principal du modal à ton compte WhatsApp Business ou à une passerelle de paiement locale (MeSomb, Campay).
​[ ] Tracking : (Optionnel) Ajouter un Pixel Meta ou Google Analytics pour suivre les entrepreneurs qui cliquent sur "Acheter".
​[ ] SEO Local : Configurer les Meta Tags avec des mots-clés comme "Templates Canva Cameroun", "Ventes Instagram Douala/Yaoundé".

## Phase 5 : Déploiement (Jour 5)
​[ ] Build : Générer les fichiers de production avec npm run build.
​[ ] Hébergement : Connecter ton dépôt GitHub à Vercel ou Netlify pour une mise en ligne automatique.
​[ ] Test Réel : Effectuer un test de paiement complet pour s'assurer que l'utilisateur reçoit bien son accès après le transfert.