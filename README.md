# llama-server-cuda

Builds do `llama-server` do [llama.cpp](https://github.com/ggml-org/llama.cpp) para usar em notebooks do **Colab** e do **Kaggle** sem compilar toda sessão.

- CUDA 12.8, código nativo para **T4 (sm_75)** e **L4 (sm_89)**. O build oficial do llama.cpp só traz PTX para a T4.
- Compilado em Ubuntu 22.04 (glibc 2.35), então roda nas imagens do Colab e do Kaggle.
- `libcudart`, `libcublas` e `libcublasLt` 12 vão no pacote, ao lado do binário (rpath `$ORIGIN`).
- O workflow [`build.yml`](.github/workflows/build.yml) compila a release mais recente do llama.cpp toda segunda-feira, ou manualmente em *Actions → Run workflow*.

## Uso

```bash
wget -q https://github.com/LatadosUnited/llama-server-cuda/releases/latest/download/llama-server-cuda12.8-sm75-sm89-linux-x64.tar.gz
mkdir -p llama && tar -xzf llama-server-cuda12.8-sm75-sm89-linux-x64.tar.gz -C llama
./llama/llama-server --version
```

Requer driver NVIDIA com suporte a CUDA 12 (≥ 525).

## Licença

O llama.cpp é MIT ([LICENSE-llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE), incluído no pacote). As bibliotecas do CUDA são redistribuídas conforme a licença do CUDA Toolkit da NVIDIA.
