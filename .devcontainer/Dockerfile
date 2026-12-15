FROM node:22-bookworm-slim AS codex
RUN npm install --global @openai/codex && codex --version

FROM rocker/r-ver:4.6.2
ARG TARGETARCH
ARG QUARTO_VERSION=1.8.27

COPY --from=codex /usr/local/bin/node /usr/local/bin/node
COPY --from=codex /usr/local/lib/node_modules/@openai /usr/local/lib/node_modules/@openai
RUN ln -s /usr/local/lib/node_modules/@openai/codex/bin/codex.js /usr/local/bin/codex \
    && codex --version \
    && apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
       curl git openssh-client libuv1-dev libpng-dev libxml2-dev libicu-dev pkg-config \
       texlive-latex-extra texlive-luatex texlive-fonts-recommended lmodern \
       texlive-plain-generic \
    && kpsewhich soul.sty \
    && rm -rf /var/lib/apt/lists/* \
    && (id ubuntu || useradd -m -s /bin/bash ubuntu)

RUN curl -fsSL -o /tmp/quarto.deb \
       "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-${TARGETARCH}.deb" \
    && dpkg -i /tmp/quarto.deb && rm /tmp/quarto.deb && quarto --version

USER ubuntu
ENV RENV_PATHS_LIBRARY=/home/ubuntu/renv-library

# Keep editor dependencies separate from the project's renv library.
RUN Rscript --vanilla -e 'lib <- "/home/ubuntu/r-editor"; dir.create(lib); .libPaths(lib); install.packages("languageserver", lib = lib, repos = "https://cloud.r-project.org", Ncpus = 2); loadNamespace("languageserver")'
