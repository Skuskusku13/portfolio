# Étape 1 : Build de l'application React + Vite
# Images épinglées par digest (supply chain) ; Dependabot (.github/dependabot.yml) propose les mises à jour.
# --platform=$BUILDPLATFORM : cette étape ne produit que des fichiers statiques, elle tourne
# donc nativement sur la machine qui construit (amd64 en CI, arm64 sur le Pi) sans émulation ;
# seule l'image finale est produite pour chaque plateforme cible (linux/amd64 pour le NAS,
# linux/arm64 pour le Raspberry Pi).
FROM --platform=$BUILDPLATFORM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33 AS builder
WORKDIR /app

# Copier les fichiers de dépendances
COPY package*.json ./

# npm clean install, sans rapport d'audit : l'endpoint d'audit npm est lent/instable,
# les vulnérabilités sont couvertes par Trivy en CI.
RUN npm ci --no-audit --no-fund

# Copier le code source (voir .dockerignore : .env*, node_modules, dist, .git exclus)
COPY . .

# URL publique de l'API de contact (portfolio-back). Vite l'inline dans le bundle
# envoyé aux navigateurs : c'est une valeur publique par nature, pas un secret,
# d'où le défaut prod ici. Surcharge : --build-arg VITE_MAILER_URL=... ou
# build.args dans .docker/docker-compose.yml. Aucun .env n'est nécessaire au build.
# Déclaré après COPY pour que changer l'URL n'invalide pas le cache de npm ci.
ARG VITE_MAILER_URL=https://back.dlyhub.com/api/contact
ENV VITE_MAILER_URL=$VITE_MAILER_URL

# Refuser un build sans URL https : un bundle avec fetch(void 0) a déjà été déployé en prod,
# le formulaire postait vers /undefined et affichait un faux succès. (Le code, lui, bascule
# sur le repli email si l'URL est absente ou invalide : src/config.ts.)
RUN case "$VITE_MAILER_URL" in https://*) ;; *) echo "ERREUR : VITE_MAILER_URL doit être une URL https (reçu : '$VITE_MAILER_URL')" >&2; exit 1 ;; esac

# Build de production
RUN npm run build

# Vérifier que Vite a bien inliné l'URL dans le bundle
RUN grep -rqF -- "$VITE_MAILER_URL" dist/assets/ || { echo "ERREUR : VITE_MAILER_URL absente du bundle" >&2; exit 1; }

# Étape 2 : Servir avec Apache (IMAGE FINALE DE PRODUCTION)
# Base Debian (httpd:2.4, trixie) et non Alpine : en décembre 2026, les dépôts Alpine aarch64
# (3.24, 3.25 et edge) sont restés plusieurs jours sans les correctifs busybox déjà publiés
# pour x86_64 (CVE-2026-124747), ce qui bloquait la publication de l'image arm64 au scan Trivy.
# Debian publie ses correctifs de sécurité arm64 en même temps que x86_64 et n'embarque pas busybox.
FROM httpd:2.4@sha256:717a057a455649a2f2717013aeb9e20afbf89fb4e588d3b5cd63aa2c8f7e6f3f

# Correctifs de sécurité Debian publiés depuis la construction de l'image de base
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/local/apache2/htdocs/

# Copier la configuration du VirtualHost
COPY ./.docker/000-default.conf /usr/local/apache2/conf/extra/000-default.conf

# Configurer Apache
RUN echo "Include /usr/local/apache2/conf/extra/000-default.conf" >> /usr/local/apache2/conf/httpd.conf && \
    sed -i '/LoadModule rewrite_module/s/^#//g' /usr/local/apache2/conf/httpd.conf && \
    sed -i '/LoadModule headers_module/s/^#//g' /usr/local/apache2/conf/httpd.conf

# Copier UNIQUEMENT les fichiers buildés (production)
COPY --from=builder /app/dist /usr/local/apache2/htdocs/

# Sonde de santé : état healthy visible dans docker ps, exploitable par compose
# (depends_on: condition: service_healthy) ou un auto-heal. Pas de port externe requis.
# L'image Debian n'a ni wget ni curl : requête HTTP via /dev/tcp de bash, sans paquet ajouté
# (chaque paquet en plus est une surface d'attaque et des CVE à suivre).
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD ["bash", "-c", "exec 3<>/dev/tcp/127.0.0.1/80 && printf 'GET / HTTP/1.0\\r\\nHost: localhost\\r\\n\\r\\n' >&3 && head -n1 <&3 | grep -q ' 200 '"]
