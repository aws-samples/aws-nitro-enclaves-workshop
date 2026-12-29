# // Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved.
# // SPDX-License-Identifier: MIT-0
#
# Builds kmstool_enclave_cli + libnsm.so and packages them as `enclave_base`.
# Based on upstream aws-nitro-enclaves-sdk-c containers/Dockerfile.al2 (v0.4.7),
# adapted for Amazon Linux 2023 (AL2 reached EOL on 2026-06-30).
#
# Dependency pins match the set upstream builds and tests against SDK v0.4.7.
# Every version is an ARG, so you can try newer ones with
#   docker build --build-arg AWS_C_IO_VERSION=vX.Y.Z ...
# NOTE: aws-c-io is intentionally held at v0.11.0 upstream (see SDK v0.4.1 notes).

ARG BASE_IMAGE=public.ecr.aws/amazonlinux/amazonlinux:2023-minimal

############################
# builder
############################
FROM ${BASE_IMAGE} AS builder

ARG RUST_TOOLCHAIN=1.92
ARG NITRO_SDK_VERSION=v0.4.7
ARG AWS_LC_VERSION=v1.12.0
ARG S2N_TLS_VERSION=v1.3.46
ARG AWS_C_COMMON_VERSION=v0.8.0
ARG AWS_C_SDKUTILS_VERSION=v0.1.2
ARG AWS_C_CAL_VERSION=v0.5.18
ARG AWS_C_IO_VERSION=v0.11.0
ARG AWS_C_COMPRESSION_VERSION=v0.2.14
ARG AWS_C_HTTP_VERSION=v0.7.6
ARG AWS_C_AUTH_VERSION=v0.6.15
ARG JSON_C_VERSION=json-c-0.16-20220414
ARG NSM_API_VERSION=v0.4.0

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# AL2023: `cmake` (not cmake3), `golang` (not go). The minimal image's dnf is microdnf.

RUN dnf upgrade -y \
 && dnf install -y \
      cmake \
      gcc \
      gcc-c++ \
      git \
      golang \
      make \
      ninja-build \
      tar \
 && dnf clean all



# Rust >= 1.92 is required by aws-nitro-enclaves-nsm-api v0.4.0 (SDK v0.4.4 release notes)

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --profile minimal --default-toolchain ${RUST_TOOLCHAIN}

ENV GOPROXY=direct
ENV CMAKE_COMMON="-DCMAKE_PREFIX_PATH=/usr -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_TESTING=0 -DCMAKE_BUILD_TYPE=Release"

WORKDIR /tmp/crt-builder

# aws-lc
RUN git clone --depth 1 -b ${AWS_LC_VERSION} https://github.com/aws/aws-lc.git aws-lc \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-lc -B aws-lc/build \
 && cmake --build aws-lc/build --parallel $(nproc) --target install

# s2n-tls
RUN git clone --depth 1 -b ${S2N_TLS_VERSION} https://github.com/aws/s2n-tls.git \
 && cmake ${CMAKE_COMMON} -S s2n-tls -B s2n-tls/build \
 && cmake --build s2n-tls/build --parallel $(nproc) --target install

# aws-c-common
RUN git clone --depth 1 -b ${AWS_C_COMMON_VERSION} https://github.com/awslabs/aws-c-common.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-common -B aws-c-common/build \
 && cmake --build aws-c-common/build --parallel $(nproc) --target install

# aws-c-sdkutils
RUN git clone --depth 1 -b ${AWS_C_SDKUTILS_VERSION} https://github.com/awslabs/aws-c-sdkutils.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-sdkutils -B aws-c-sdkutils/build \
 && cmake --build aws-c-sdkutils/build --parallel $(nproc) --target install

# aws-c-cal
RUN git clone --depth 1 -b ${AWS_C_CAL_VERSION} https://github.com/awslabs/aws-c-cal.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-cal -B aws-c-cal/build \
 && cmake --build aws-c-cal/build --parallel $(nproc) --target install

# aws-c-io (vsock enabled - required inside the enclave)
RUN git clone --depth 1 -b ${AWS_C_IO_VERSION} https://github.com/awslabs/aws-c-io.git \
 && cmake ${CMAKE_COMMON} -DUSE_VSOCK=1 -GNinja -S aws-c-io -B aws-c-io/build \
 && cmake --build aws-c-io/build --parallel $(nproc) --target install

# aws-c-compression (was http:// in the old file)
RUN git clone --depth 1 -b ${AWS_C_COMPRESSION_VERSION} https://github.com/awslabs/aws-c-compression.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-compression -B aws-c-compression/build \
 && cmake --build aws-c-compression/build --parallel $(nproc) --target install

# aws-c-http
RUN git clone --depth 1 -b ${AWS_C_HTTP_VERSION} https://github.com/awslabs/aws-c-http.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-http -B aws-c-http/build \
 && cmake --build aws-c-http/build --parallel $(nproc) --target install

# aws-c-auth
RUN git clone --depth 1 -b ${AWS_C_AUTH_VERSION} https://github.com/awslabs/aws-c-auth.git \
 && cmake ${CMAKE_COMMON} -GNinja -S aws-c-auth -B aws-c-auth/build \
 && cmake --build aws-c-auth/build --parallel $(nproc) --target install

# json-c (static)
RUN git clone --depth 1 -b ${JSON_C_VERSION} https://github.com/json-c/json-c.git \
 && cmake ${CMAKE_COMMON} -DBUILD_SHARED_LIBS=OFF -GNinja -S json-c -B json-c/build \
 && cmake --build json-c/build --parallel $(nproc) --target install

# aws-nitro-enclaves-nsm-api -> libnsm.so + nsm.h
RUN git clone --depth 1 -b ${NSM_API_VERSION} https://github.com/aws/aws-nitro-enclaves-nsm-api.git \
 && . "$HOME/.cargo/env" \
 && cd aws-nitro-enclaves-nsm-api \
 && cargo build --release --jobs $(nproc) -p nsm-lib \
 && mv target/release/libnsm.so /usr/lib64/ \
 && mv target/release/nsm.h /usr/include/

# aws-nitro-enclaves-sdk-c (kmstool_enclave_cli)
# Docs target dropped (doxygen not installed) - not needed for enclave_base.
RUN git clone --depth 1 -b ${NITRO_SDK_VERSION} https://github.com/aws/aws-nitro-enclaves-sdk-c.git \
 && cmake -DCMAKE_PREFIX_PATH=/usr -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -GNinja \
      -S aws-nitro-enclaves-sdk-c -B aws-nitro-enclaves-sdk-c/build \
 && cmake --build aws-nitro-enclaves-sdk-c/build --parallel $(nproc) --target install

# Sanity check: show runtime deps, fail if anything is unresolved
RUN ldd /usr/bin/kmstool_enclave_cli \
 && ! ldd /usr/bin/kmstool_enclave_cli | grep -q "not found"

############################
# enclave_base
############################
FROM ${BASE_IMAGE} AS enclave_base
WORKDIR /app

# Same output layout as before (/app/libnsm.so, /app/kmstool_enclave_cli) so downstream
# build scripts keep working; libnsm.so is also placed on the default loader path.
COPY --from=builder /usr/lib64/libnsm.so /app/libnsm.so
COPY --from=builder /usr/lib64/libnsm.so /usr/lib64/libnsm.so
COPY --from=builder /usr/bin/kmstool_enclave_cli /app/kmstool_enclave_cli

