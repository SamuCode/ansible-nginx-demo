# Image "serveur" minimale : Ubuntu + Python (Ansible a besoin de Python sur la cible, sudo pour "become")
FROM ubuntu:24.04
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 sudo \
 && rm -rf /var/lib/apt/lists/*
# Le conteneur reste allumé pour qu'Ansible puisse s'y connecter
CMD ["sleep", "infinity"]
