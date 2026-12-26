# Debian 12-slim multi-platform index. Recheck both native child manifests
# together before repinning the base or changing the compiler.
FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c AS build
# Only build tools come from the moving, signed Bookworm repositories.
# If a mirror fails, retry the signed suite and check the installed versions.
RUN apt-get -o Acquire::Retries=3 update \
 && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
      ca-certificates curl gcc libc6-dev make \
 && rm -rf /var/lib/apt/lists/* \
 && gcc --version && make --version
WORKDIR /build
# The upstream URL is unversioned. Stop on changes and verify the new
# distribution, version directory and notices before changing this digest.
RUN set -eu; \
    curl --fail --location --proto '=https' --retry 4 -o source.tgz \
      https://ccb.jhu.edu/software/ASprofile/ASprofile.tar.gz; \
    echo 'd65107aeaf55aaa3ef9d11c2a26052edd4c69fb8b6a3524d6e390a15c55c8879  source.tgz' | sha256sum -c -; \
    tar -xzf source.tgz --wildcards 'ASprofile.b-1.0.4/*.c' 'ASprofile.b-1.0.4/*.h' \
      'ASprofile.b-1.0.4/*.pl' ASprofile.b-1.0.4/makefile ASprofile.b-1.0.4/COPYRIGHT \
      ASprofile.b-1.0.4/CHANGELOG ASprofile.b-1.0.4/COMPILING ASprofile.b-1.0.4/README; \
    cd ASprofile.b-1.0.4; \
    test ! -e extract-as && test ! -e extract-as-fpkm; \
    make all; \
    install -d -m 0755 /out/bin /out/share/asprofile; \
    install -m 0755 extract-as extract-as-fpkm summarize_as.pl collect_fpkm.pl /out/bin; \
    install -m 0644 *.c *.h *.pl makefile COPYRIGHT CHANGELOG COMPILING README \
      /usr/share/common-licenses/GPL-2 /out/share/asprofile

FROM debian:12-slim@sha256:8fc23199a66929a35c183c2592c022cd5a99f07fd512fc0e1b9cee4b7329fe2c
COPY --from=build /out/ /usr/local/
ENV TAFFISH_ENV=TAFFISH TAFFISH_NAME=asprofile
# Use perl-base from the pinned image. Check the original programs in place.
RUN set -eu; \
    test "$(head -n 1 /usr/local/share/asprofile/CHANGELOG)" = '11.15.13 v. b-1.0.4'; \
    for p in extract-as extract-as-fpkm summarize_as.pl collect_fpkm.pl; do \
      test -x "/usr/local/bin/$p"; \
    done; \
    perl -c /usr/local/bin/summarize_as.pl; \
    perl -c /usr/local/bin/collect_fpkm.pl; \
    printf '>test\n' > /tmp/test.hdr; \
    extract-as /dev/null /tmp/test.hdr > /tmp/events; \
    grep -q '^#event_id' /tmp/events; \
    rm /tmp/test.hdr /tmp/events
