# syntax=docker/dockerfile:1.6
    #----- Ubuntu base image -----#
    # FROM ubuntu:20.04
    FROM ubuntu:22.04
    # FROM ubuntu:24.04

    #----- Set bash as default shell -----#
    SHELL ["/bin/bash", "-lc"]

    #----- Install dependencies -----#
    # apt-get update
    RUN apt-get update -qq
    ARG DEBIAN_FRONTEND=noninteractive

    # nice-to-have tools
    RUN apt-get install -y python3 python3-dev python3-numpy binutils openssl dpkg-dev 
    RUN apt-get install -y vim emacs tmux libtool automake make git wget curl gcc g++ gfortran

    # ROOT dependencies
    RUN apt-get install -y ca-certificates cmake davix-dev dcap-dev fonts-freefont-ttf
    RUN apt-get install -y libafterimage-dev libcfitsio-dev libfcgi-dev libfftw3-dev libfreetype6-dev libftgl-dev libgfal2-dev libgif-dev libgl2ps-dev libglew-dev libglu-dev libgraphviz-dev libgsl-dev libjpeg-dev liblz4-dev liblzma-dev libmysqlclient-dev libpng-dev libpq-dev libsqlite3-dev libssl-dev libtbb-dev libtiff-dev libx11-dev libxext-dev libxft-dev libxml2-dev libxpm-dev libxxhash-dev libz-dev libzstd-dev 
    RUN apt-get install -y libpcre3-dev protobuf-compiler
    RUN apt-get install -y locales srm-ifce-dev unixodbc-dev
    # For Ubuntu 20:04
    # RUN apt install -y nlohmann-json3-dev
    # For Ubuntu 22:04
    RUN apt install -y nlohmann-json3-dev
    # For Ubuntu 24:04
    # RUN apt install -y libvdt-dev xrootd-plugins
    
    # nptool dependency
    RUN apt-get install -y qtdeclarative5-dev libxerces-c-dev

    # RIBF online library dependency
    RUN apt-get install -y libxmu-dev libzmq3-dev pkg-config libboost-dev libreadline-dev libncurses-dev libexpat1-dev 

    # cleanup apt
    RUN rm -rf /var/lib/apt/lists/*

    #------ Install ROOT_v6 ------#
    ARG ROOT_VERSION=v6-32-20
    ARG root_prefix=/root/root_v6
    ARG BUILD_JOBS=4

    RUN mkdir -p ${root_prefix}/src ${root_prefix}/build ${root_prefix}/install
    RUN git clone --branch ${ROOT_VERSION} --depth=1 https://github.com/root-project/root.git ${root_prefix}/src
    WORKDIR ${root_prefix}/build
    RUN cmake -DCMAKE_INSTALL_PREFIX=${root_prefix}/install -Dmathmore=ON -Dxrootd=OFF -Dclad=OFF -Dvdt=OFF ${root_prefix}/src
    RUN cmake --build . --target install -- -j${BUILD_JOBS}

    # ROOT environment variables in 'source ${root_prefix}/install/bin/thisroot.sh'
    ENV MANPATH=${root_prefix}/install/man:
    ENV LD_LIBRARY_PATH=${root_prefix}/install/lib
    ENV PATH=${root_prefix}/install/bin:$PATH
    ENV ROOTSYS=${root_prefix}/install
    ENV PYTHONPATH=${root_prefix}/install/lib
    ENV CMAKE_PREFIX_PATH=${root_prefix}/install

    #------ Install GEANT4_v10 ------#
    ARG GEANT4_VERSION=geant4-10.7-release
    ARG geant4_prefix=/root/geant4_v10

    RUN mkdir -p ${geant4_prefix}/install ${geant4_prefix}/build ${geant4_prefix}/src
    RUN git clone --branch ${GEANT4_VERSION} --depth=1 https://github.com/Geant4/geant4.git ${geant4_prefix}/src
    WORKDIR ${geant4_prefix}/build
    RUN cmake -DCMAKE_CXX_FLAGS="-include cstdint" -DGEANT4_INSTALL_DATA=OFF -DGEANT4_USE_GDML=ON -DGEANT4_USE_OPENGL_X11=ON -DGEANT4_USE_QT=ON -DCMAKE_INSTALL_PREFIX=${geant4_prefix}/install ${geant4_prefix}/src 
    RUN make -j${BUILD_JOBS}
    RUN make install

    #------ Set ROOT & GEANT4 env variables in .bashrc ------#
    RUN echo "source ${root_prefix}/install/bin/thisroot.sh" >> /root/.bashrc
    # RUN echo "source ${geant4_prefix}/install/share/Geant4-10.7.4/geant4make/geant4make.sh" >> /root/.bashrc
    ENV Geant4_DIR=${geant4_prefix}/install/lib/Geant4-10.7.4
    ENV CMAKE_PREFIX_PATH=${root_prefix}/install:${geant4_prefix}/install
    ENV PATH=${geant4_prefix}/install/bin:${PATH}
    ENV LD_LIBRARY_PATH=${geant4_prefix}/install/lib:${LD_LIBRARY_PATH}

    ARG g4data=/root/idaten/geant4_data
    ENV G4ABLADATA=${g4data}/G4ABLA3.1
    ENV G4LEDATA=${g4data}/G4EMLOW7.13
    ENV G4ENSDFSTATEDATA=${g4data}/G4ENSDFSTATE2.3
    ENV G4NEUTRONHPDATA=${g4data}/G4NDL4.6
    ENV G4LEVELGAMMADATA=${g4data}/PhotonEvaporation5.7
    ENV G4PARTICLEXSDATA=${g4data}/G4PARTICLEXS3.1.1
    ENV G4PIIDATA=${g4data}/G4PII1.3
    ENV G4SAIDXSDATA=${g4data}/G4SAIDDATA2.0
    ENV G4INCLDATA=${g4data}/G4INCL1.0
    ENV G4RADIOACTIVEDATA=${g4data}/RadioactiveDecay5.6
    ENV G4REALSURFACEDATA=${g4data}/RealSurface2.2
    ENV G4PARTICLEHPDATA=${g4data}/G4TENDL1.3.2

    #------ Install cppzmq (header-only C++ binding for ZeroMQ) ------#
    ARG CPPZMQ_VERSION=v4.9.0
    RUN git clone --branch ${CPPZMQ_VERSION} --depth=1 https://github.com/zeromq/cppzmq.git /tmp/cppzmq && \
        cmake -S /tmp/cppzmq -B /tmp/cppzmq/build -DCPPZMQ_BUILD_TESTS=OFF && \
        cmake --build /tmp/cppzmq/build --target install && \
        rm -rf /tmp/cppzmq

    #------ Install RIBF online library (online_distribution) ------#
    ARG online_prefix=/root/online_distribution
    COPY online_distribution.tar.gz /tmp/online_distribution.tar.gz
    RUN mkdir -p ${online_prefix}/src ${online_prefix}/build ${online_prefix}/install && \
        tar -xzf /tmp/online_distribution.tar.gz -C ${online_prefix}/src --strip-components=1 && \
        rm /tmp/online_distribution.tar.gz
    WORKDIR ${online_prefix}/build
    RUN cmake -DCMAKE_INSTALL_PREFIX=${online_prefix}/install ${online_prefix}/src
    RUN make -j${BUILD_JOBS} install

    # Same as 'source ${online_prefix}/install/bin/setuponline.sh', but applies to every shell
    ENV ONLINE_MAIN=${online_prefix}/install
    ENV OFFLINE_MAIN=${online_prefix}/install
    ENV PATH=${online_prefix}/install/bin:${PATH}
    ENV LD_LIBRARY_PATH=${online_prefix}/install/lib:${LD_LIBRARY_PATH}
    ENV ROOT_INCLUDE_PATH=${online_prefix}/install/include:${online_prefix}/install/include/Event:${online_prefix}/install/include/pmonitor

    #------ Setup anaroot & nptool ------#
    RUN echo "source /root/idaten/nptool-hypatia/nptool.sh" >> /root/.bashrc
    RUN echo "source /root/idaten/anaroot/setup.sh" >> /root/.bashrc

    # ----------- User Setting ------------- #
    ARG GITHUB_USERNAME
    ARG GIT_USER_EMAIL
    RUN mkdir -p /etc/ssh && ssh-keyscan github.com >> /etc/ssh/ssh_known_hosts

    RUN git config --system user.name "${GITHUB_USERNAME}" && \
        git config --system user.email "${GIT_USER_EMAIL}" && \
        git config --system url."git@github.com:".insteadOf "https://github.com/" && \
        git config --system --add safe.directory /root/idaten
    RUN git config --global user.name "${GITHUB_USERNAME}" && git config --global user.email "${GIT_USER_EMAIL}"

    # Quality of life
    RUN echo "alias ll='ls -lah'" >> /root/.bashrc
    RUN echo "alias emn='emacs -nw'" >> /root/.bashrc
    RUN echo "alias root='root -l'" >> /root/.bashrc
    RUN echo "alias acd='cd /root/idaten/anaroot/run'" >> /root/.bashrc
    
    #------ Final Settings -----#
    WORKDIR /root/idaten
