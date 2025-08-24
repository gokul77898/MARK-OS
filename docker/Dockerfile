# Configuration file to setup the Docker container of Redox

FROM rustlang/rust:nightly

ENV IMAGE_NAME=redox-os-docker

RUN set -ex;                                                                   \
    apt-get update;                                                            \
    apt-get install -q -y --no-install-recommends                              \
        apt-transport-https                                                    \
        bison                                                                  \
        flex                                                                   \
        fuse                                                                   \
        gosu                                                                   \
        libfuse-dev                                                            \
        nasm                                                                   \
        qemu-utils                                                             \
        sudo                                                                   \
        texinfo                                                                \
        autopoint                                                              \
        git                                                                    \
        cmake                                                                  \
        gperf                                                                  \
        libhtml-parser-perl                                                    
RUN mkdir -p /opt/redox-toolchain && \
    curl -L https://static.redox-os.org/toolchain/x86_64-unknown-redox/gcc-install.tar.gz | tar -xz -C /opt/redox-toolchain && \
    echo 'export PATH=/opt/redox-toolchain/x86_64-unknown-redox-gcc/bin:$PATH' >> /etc/profile

COPY docker/entrypoint.sh /usr/local/bin/

ENTRYPOINT ["bash", "/usr/local/bin/entrypoint.sh"]
CMD ["/bin/bash"]
