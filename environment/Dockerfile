# hash:sha256:da9679ae9f5e58648bb1c6d9493a286c9c8e50d44841fd04b389fa0adcac387a
ARG REGISTRY_HOST
FROM $REGISTRY_HOST/codeocean/mambaforge3:24.5.0-0-python3.12.4-ubuntu22.04

ARG DEBIAN_FRONTEND=noninteractive
ARG GIT_ASKPASS
COPY git-ask-pass /

RUN conda install -y --channel=conda-forge \
        anywidget==0.11.0 \
        arraylake==1.0.3 \
        cftime==1.6.5 \
        coiled==1.134.1 \
        dask==2026.3.0 \
        distributed==2026.3.0 \
        flox==0.11.2 \
        geopandas==1.1.3 \
        h5netcdf==1.8.1 \
        hvplot==0.12.2 \
        icechunk==2.0.6 \
        ipyleaflet==0.20.0 \
        jq==1.8.1 \
        jupyter==1.1.1 \
        maplibre==0.3.6 \
        matplotlib==3.10.9 \
        nc-time-axis==1.4.1 \
        netcdf4==1.7.4 \
        numbagg==0.9.4 \
        numcodecs==0.16.5 \
        numpy==2.4.6 \
        obstore==0.10.0 \
        pandas==2.3.3 \
        polars==1.41.2 \
        pooch==1.9.0 \
        pydap==3.5.9 \
        s3fs==2026.4.0 \
        scipy==1.17.1 \
        seaborn==0.13.2 \
        sqlite>=3.45 \
        tiledb-py==0.36.1 \
        xarray==2026.4.0 \
        xvec==0.5.2 \
        zarr==3.2.1 \
    && conda clean -ya

RUN pip install -U --no-cache-dir \
    pcodec==1.0.2 \
    tensorstore==0.1.84

ADD "https://github.com/coder/code-server/releases/download/v4.123.0/code-server-4.123.0-linux-amd64.tar.gz" /.code-server/code-server.tar.gz

RUN cd /.code-server \
    && tar -xvf code-server.tar.gz \
    && rm code-server.tar.gz \
    && ln -s /.code-server/code-server-4.123.0-linux-amd64/bin/code-server /usr/bin/code-server \
    && mkdir -p /.vscode/extensions
