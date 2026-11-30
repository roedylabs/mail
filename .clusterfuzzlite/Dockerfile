# Build image for ClusterFuzzLite (.github/workflows/fuzz.yml): the targets
# in fuzz/ with libFuzzer and the sanitizers of OSS-Fuzz.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:99ce521d18330119973205ac941a46f3aa5a1b13eb41d193127d1a1321e95c84

# The image's nightly is older than the dependencies need; a fixed one keeps
# the build reproducible.
ENV RUSTUP_TOOLCHAIN=nightly-2026-11-01
RUN rustup toolchain install "$RUSTUP_TOOLCHAIN" --profile minimal --component rust-src

COPY . $SRC/mail
WORKDIR $SRC/mail
COPY .clusterfuzzlite/build.sh $SRC/
