# syntax=docker/dockerfile:1
# check=error=true

# ghcr.io/blish/ghostscript:<version>
# Ghostscript for ZUGFeRD invoice PDFs. Debian trixie ships 10.05.1, whose ZUGFeRD embedding
# PDFBox can't read; 10.06+ is needed. Not part of the ruby images: apps that need it copy
# this image's /usr/local into their final stage. Separate from ../Dockerfile, which is
# built per Ruby version.
# Releases: https://github.com/ArtifexSoftware/ghostpdl-downloads/releases
# The debian image is pinned by digest; Dependabot updates it.
# Updated by bin/update-ghostscript (weekly via .github/workflows/update-ghostscript.yml).
FROM docker.io/library/debian:trixie-slim@sha256:a72b4433de1cf7d6bae0c4cee74d0547f58601a643b3375f070c51600d63b6b2 AS ghostscript-build
ARG GHOSTSCRIPT_VERSION=10.08.1
ARG GHOSTSCRIPT_TAG=gs10081
ADD --checksum=sha256:a5e504299d3a605b86d7306d73f8be37a4531a492de2bccc22f4c3ff3b1c6594 \
    https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/${GHOSTSCRIPT_TAG}/ghostscript-${GHOSTSCRIPT_VERSION}.tar.gz /tmp/
RUN apt-get update -qq && \
    apt-get install --no-install-recommends -y \
      build-essential && \
    tar xzf "/tmp/ghostscript-${GHOSTSCRIPT_VERSION}.tar.gz" -C /tmp
WORKDIR /tmp/ghostscript-${GHOSTSCRIPT_VERSION}
RUN ./configure --without-x --disable-cups --disable-gtk --disable-dbus --disable-fontconfig \
      --without-tesseract --without-libidn --without-libpaper && \
    make -j"$(nproc)" && \
    make install DESTDIR=/ghostscript && \
    rm -rf /ghostscript/usr/local/share/man /ghostscript/usr/local/share/doc

FROM scratch AS ghostscript
COPY --from=ghostscript-build /ghostscript/usr/local/ /usr/local/
