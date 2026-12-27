FROM jenkins/jenkins:lts

# Ajoute le client Docker (et buildx) pour que les pipelines puissent lancer docker build/push et Testcontainers.
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-buildx /usr/local/libexec/docker/cli-plugins/docker-buildx
