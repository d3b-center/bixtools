ARG PLATFORM=linux/amd64

FROM --platform=${PLATFORM} images.sbgenomics.com/milos_nikolic/cnvkit:0.9.3
LABEL maintainer="Miguel Brown <brownm28@chop.edu>"
LABEL description="Modified patch to allow batch mode to accept sample-sex param. \
Also applied critical bug fix - see https://github.com/kids-first/cnvkit/releases/tag/v0.9.3-hotfix-1"
LABEL version="v0.9.3-hotfix-1"

ENV CNVKIT_VERSION="0.9.3-hotfix-1"

RUN curl -L https://github.com/kids-first/cnvkit/archive/refs/tags/v${CNVKIT_VERSION}.tar.gz | tar xz \
&& pip uninstall -y cnvkit && pip install cnvkit-${CNVKIT_VERSION}/ \
&& rm -rf cnvkit-${CNVKIT_VERSION}/
COPY Dockerfile .