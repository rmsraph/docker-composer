FROM cgr.dev/chainguard/php:8.5-dev AS build

USER root

RUN apk update && apk add --no-cache \
    7zip \
    bash \
    coreutils \
    git \
    make \
    openssh-client \
    patch \
    tini \
    unzip \
    zip \
    php-8.5-bz2 \
    php-8.5-zip \
    pax-utils

RUN printf "# composer php cli ini settings\n\
date.timezone=UTC\n\
memory_limit=-1\n\
" > /etc/php/php-cli.ini

ENV COMPOSER_ALLOW_SUPERUSER=1
ENV COMPOSER_HOME=/tmp
ENV COMPOSER_VERSION=2.2.33

RUN set -eux ; \
  curl --silent --fail --location --retry 3 --output /tmp/keys.dev.pub \
    --url https://raw.githubusercontent.com/composer/composer.github.io/e7f28b7200249f8e5bc912b42837d4598c74153a/snapshots.pub ; \
  echo 572b963c4b7512a7de3c71a788772440b1996d918b1d2b5354bf8ba2bb057fadec6f7ac4852f2f8a8c01ab94c18141ce0422aec3619354b057216e0597db5ac2 /tmp/keys.dev.pub | sha512sum --strict --check ; \
  curl --silent --fail --location --retry 3 --output /tmp/keys.tags.pub \
    --url https://raw.githubusercontent.com/composer/composer.github.io/e7f28b7200249f8e5bc912b42837d4598c74153a/releases.pub ; \
  echo 47f374b8840dcb0aa7b2327f13d24ab5f6ae9e58aa630af0d62b3d0ea114f4a315c5d97b21dcad3c7ffe2f0a95db2edec267adaba3f4f5a262abebe39aed3a28 /tmp/keys.tags.pub | sha512sum --strict --check ; \
  curl --silent --fail --location --retry 3 --output /tmp/installer.php \
    --url https://raw.githubusercontent.com/composer/getcomposer.org/f24b8f860b95b52167f91bbd3e3a7bcafe043038/web/installer ; \
  echo 3137ad86bd990524ba1dedc2038309dfa6b63790d3ca52c28afea65dcc2eaead16fb33e9a72fd2a7a8240afaf26e065939a2d472f3b0eeaa575d1e8648f9bf19 /tmp/installer.php | sha512sum --strict --check ; \
  php /tmp/installer.php --no-ansi --install-dir=/usr/bin --filename=composer --version=${COMPOSER_VERSION} ; \
  composer --ansi --version --no-interaction ; \
  rm -f /tmp/installer.php ; \
  find /tmp -type d -exec chmod -v 1777 {} +

RUN mkdir -p /app /runtime-deps /runtime-deps/bin && chown php:php /app && ln -s /usr/bin/bash /runtime-deps/bin/sh && ln -s /usr/bin/bash /runtime-deps/bin/bash

# collect runtime deps
RUN lddtree --copy-to-tree /runtime-deps --skip-non-elfs /usr/lib/php/modules/*.so && \
    lddtree --copy-to-tree /runtime-deps --bindir /usr/bin --libdir /usr/lib --skip-non-elfs \
      /usr/bin/tini /usr/bin/git /usr/bin/curl /usr/bin/unzip /usr/bin/zip \
      /usr/bin/patch /usr/bin/make /usr/bin/bash /usr/bin/ssh /usr/bin/7z /usr/bin/7zz \
      /usr/bin/env

COPY docker-entrypoint.sh /docker-entrypoint.sh

FROM cgr.dev/chainguard/php:8.5 AS binary-with-runtime

LABEL org.opencontainers.image.title="Composer"
LABEL org.opencontainers.image.description="Composer on Chainguard PHP"
LABEL org.opencontainers.image.source="https://github.com/rmsraph/docker-composer"

COPY --from=build /runtime-deps/ /
COPY --from=build /etc/php/conf.d/ /etc/php/conf.d/
COPY --from=build /etc/php/php-cli.ini /etc/php/php-cli.ini
COPY --from=build /usr/bin/composer /usr/bin/composer
COPY --from=build /docker-entrypoint.sh /docker-entrypoint.sh
COPY --from=build /app /app

ENV COMPOSER_ALLOW_SUPERUSER=1
ENV COMPOSER_HOME=/tmp

WORKDIR /app
USER php
ENTRYPOINT ["/usr/bin/bash", "/docker-entrypoint.sh"]
CMD ["composer"]

FROM scratch AS standalone-binary
COPY --from=build /usr/bin/composer /composer

FROM binary-with-runtime AS default
