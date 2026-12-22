# Full dependency rebuild. For source-only releases use Dockerfile.argo-cleanup.
FROM condaforge/mambaforge:latest AS base
ENV PIP_NO_CACHE_DIR=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app

FROM base AS builder
RUN apt-get update && apt-get install -y --no-install-recommends build-essential git curl wget \
    && rm -rf /var/lib/apt/lists/*
COPY environment.yml ./
RUN mamba env create -f environment.yml && mamba clean -afy
COPY colabfold_environment.yml ./
RUN mamba env create -f colabfold_environment.yml && mamba clean -afy

# Keep the two interpreters isolated and their absolute prefixes unchanged.
FROM base
COPY --from=builder /opt/conda/envs/highfold_c2c/ /opt/conda/envs/highfold_c2c/
COPY --from=builder /opt/conda/envs/colabfold/ /opt/conda/envs/colabfold/
RUN mkdir -p /tmp/highfold_c2c/logs /tmp/highfold_c2c/resource /app/checkpoints
COPY --chmod=755 scripts/colabfold_batch /usr/local/bin/colabfold_batch
COPY alphafold/ alphafold/
COPY colabfold/ colabfold/
COPY c2c/ c2c/
COPY scripts/ scripts/
COPY utils/ utils/
COPY pyproject.toml README.md LICENSE ./
COPY src/ src/
RUN mamba run -n highfold_c2c python -m pip install --no-deps -e .

# The workflow mounts the checkpoint and the versioned ColabFold parameters read-only.
ENTRYPOINT ["mamba", "run", "--no-capture-output", "-n", "highfold_c2c"]
CMD ["python", "-m", "highfold_c2c.steps", "--help"]
