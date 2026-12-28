# Deep Hold'em AI Build and Reproducibility Checklist

Deep Hold'em AI includes Python research code, C++ components, model paths and historical scripts. The public README advises checking the environment and configuration before attempting a larger training run. Treat the commands below as inspection steps; they do not certify that a particular commit builds on every operating system.

## Capture the exact environment

Clone the repository and record the commit before changing files. Note the operating system, Python, compiler, CMake and framework versions that the selected module requires. Review [conf/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/conf), [cmake/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/cmake), [tests/](https://github.com/deeptexas-ai/deep-holdem-ai/tree/main/tests), and the actual arguments of main.py, run.py and train scripts.

The repository root includes [DEPLOYMENT-CHECKLIST.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/DEPLOYMENT-CHECKLIST.md). It calls out secret removal, offline demo boundaries and verification of CFR, equity, range, state and replay workflows. Start with a small test in an isolated environment; investigate import and native-extension errors before changing assertions.

## Preserve reproducibility

Archive non-secret configuration, model hashes, logs, seeds, hardware details and the source commit. Distinguish fresh, resumed and interrupted runs. For any reported game result, state the metric and the experiment conditions; do not infer performance from a successful process exit.

Review [License.md](https://github.com/deeptexas-ai/deep-holdem-ai/blob/main/License.md) before reuse or distribution. Its commercial-authorization section should be read alongside the license terms and the exact materials being delivered.

Related: [Repository architecture](poker-ai-architecture.md) · [Benchmark interpretation](poker-gto-research.md)
