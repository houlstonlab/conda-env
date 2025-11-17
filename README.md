# Conda Environment Builder

This directory contains conda environment definitions and a GitHub Actions workflow to automatically build and export conda environments.

## Structure

Each environment should be in its own directory following the pattern `toolname_version/`:

```
conda-env/
├── .github/workflows/conda-build-export.yml
├── bcftools_1.9/
│   └── environment.yml
├── python_3.9/
│   └── environment.yml
└── README.md
```

## Workflow

The GitHub Actions workflow (`conda-build-export.yml`) automatically:

1. **Triggers** on pushes to main branch when `*_*/environment.yml` files are changed
2. **Builds** each conda environment from its YAML file
3. **Exports** the environment in multiple formats:
   - `*_full.yml`: Complete environment export with all dependencies and versions
   - `*_history.yml`: Environment export from history (only explicitly requested packages)
   - `*_explicit.txt`: Explicit list of packages with URLs for exact reproduction
   - `*.tar.gz`: Pre-built environment package for direct installation
45. **Uploads**  environment artifacts: `conda-env-toolname_version` (one per environment)

## Download Pre-built Environment

1. Go to **Actions** → **Latest workflow run** → Download **"conda-env-toolname_version"** artifact
2. Extract and install:
```bash
# Extract the environment archive  
mkdir -p $HOME/conda/envs/toolname_version
tar -xzf toolname_version.tar.gz -C $HOME/conda/envs/toolname_version

# Fix paths and activate
source $HOME/conda/envs/toolname_version/bin/activate
conda-unpack
conda activate toolname_version
```

