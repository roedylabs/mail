# Build image for ClusterFuzzLite (.github/workflows/fuzz.yml): the targets
# in fuzz/ with libFuzzer and the sanitizers of OSS-Fuzz.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:6f8e76ed447d22b110c981db608e20d9cd4d3a805d4276f356d28f8462314164

# The image's nightly is older than the dependencies need; a fixed one keeps
# the build reproducible.
ENV RUSTUP_TOOLCHAIN=nightly-2026-11-01
RUN rustup toolchain install "$RUSTUP_TOOLCHAIN" --profile minimal --component rust-src

COPY . $SRC/mail
WORKDIR $SRC/mail
COPY .clusterfuzzlite/build.sh $SRC/
