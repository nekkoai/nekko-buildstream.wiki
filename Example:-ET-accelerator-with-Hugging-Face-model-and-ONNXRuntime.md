# Quickstart - tl;dr

```
$ git clone https://github.com/nekkoai/hacks
$ cd hacks/onnx
$ docker pull ghcr.io/nekkoai/nekko-legacy:latest
$ ./launch-legacy.sh
[...within launched container...]
$ hf download rvs/llama3_awq_int4_complete
$ ./run-llama3-example.sh 2>&1 | tee llama3-example.log
```

# Helper Scripts

* Source: [nekkoai/hacks](https://github.com/nekkoai/hacks)

```
$ git clone https://github.com/nekkoai/hacks
$ cd hacks/onnx
```

# Fetch Docker container

* [Published Docker containers](https://github.com/orgs/nekkoai/packages?visibility=public)

`nekko-legacy` container includes an ONNXRuntime fork that supports ET accelerators.

```
$ docker pull ghcr.io/nekkoai/nekko-legacy:latest
```

# Launch Docker container

There is a helper script in hacks repository called `launch-legacy.sh` that will invoke the container with the appropriate flags.

```
$ ./launch-legacy.sh
```

For reference, as of this writing, the script is:
```
docker run -it --rm --device=/dev/et0_mgmt --device=/dev/et0_ops --privileged -e HF_HOME=/workspace/hf -v $HOME:/home/et -v `pwd`:/workspace -v $HOME/.cache/huggingface:/workspace/hf -w /workspace ghcr.io/nekkoai/nekko-legacy:latest /bin/bash
```

# Fetch Huggingface Model

Once inside the container, you can pull down a [supported llama3 model](https://huggingface.co/rvs/llama3-8b-Instruct-kvc-AWQ-int4-onnx).

```
$ hf download rvs/llama3_awq_int4_complete
```

If the container is launched with the helper script, HF will store it in the host's directory space so it will be cached for later runs as HF_HOME is set appropriately.

# Run inference with ONNXRuntime

```
$ ./run-llama3-model.sh 2>&1 | tee llama3-example.log
```

For reference, as of this writing, the script is:
```
python /workspace/llm-kvc.py --model=$HF_HOME/hub/models--rvs--llama3_awq_int4_complete/snapshots/2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac/model.onnx --tokenizer=$HF_HOME/hub/models--rvs--llama3_awq_int4_complete/snapshots/2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac -g 100 --etglow-implementation=llm_kvc_inference_iobindings -d onnxruntime_bundles
```

# Sample Output

```
Running model: llama3-8b-Instruct-kvc-AWQ-int4-onnx
    Prompt size: : 5
    Generating #tokens: 100
    ONNX symbols: {'batch': 1, 'sequence': 1, 'past_sequence': 255, 'past_sequence+sequence': 256, 'context': 2048, 'context-sequence': 2047}
CPU EP results:
    Compilation took 2.39s
    Inference took 95.40s (1.05 tokens/s)
    Perplexity value: 0.38
    Question and answer[0]: Who is Messi? Lionel Messi is a professional footballer who plays for the Argentina national team and the Spanish club Barcelona. He is widely regarded as one of the greatest footballers of all time, known for his exceptional dribbling skills, speed, and goal-scoring ability. Messi has won numerous awards and accolades throughout his career, including six Ballon d'Or awards, ten La Liga titles, and four UEFA Champions League titles. He is also the all-time leading scorer for both Barcelona
ETGlow EP results:
    Compilation took 52.67s
    Inference took 19.68s (5.08 tokens/s)
    Perplexity value: 0.38
    Question and answer[0]: Who is Messi? Lionel Messi is a professional footballer who plays for the Argentina national team and the Spanish club Barcelona. He is widely regarded as one of the greatest footballers of all time, known for his exceptional dribbling skills, speed, and goal-scoring ability. Messi has won numerous awards and accolades throughout his career, including six Ballon d'Or awards, ten La Liga titles, and four UEFA Champions League titles. He is also the all-time leading scorer for both Barcelona
```

# Profile analysis with onnxruntime

As described in [Visual Performance Analysis with ONNXRuntime](https://www.esperanto.ai/blog/visual-performance-analysis-with-onnxruntime/), the `onnxruntime` stack does contain profiling flags that captures device timing.

To capture a trace with `llm-kvc.py`, add `--enable-tracing` flag to your run within the `onnxruntime` container - e.g.:

```
python /workspace/llm-kvc.py --model=$HF_HOME/hub/models--rvs--llama3_awq_int4_complete/snapshots/2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac/model.onnx --tokenizer=$HF_HOME/hub/models--rvs--llama3_awq_int4_complete/snapshots/2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac -g 100 --etglow-implementation=llm_kvc_inference_iobindings -d onnxruntime_bundles --enable-tracing
```

`llm-kvc.py` will create two trace files in the current directory - one for CPU EP and one for ETGlow EP - eg:

```
2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac_cpu_window_1_2025-08-21_20-56-45.json
2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac_etglow_window_1_2025-08-21_20-58-24.json
```

For reference, here is an [example ETGlow JSON trace](https://github.com/user-attachments/files/21940582/soc8-2b72728cc8050e38d2c1cf0a17e906f3caf2f3ac_etglow_window_1_2025-08-21_19-37-50.json).
 
You can then load these json traces into Perfetto via browsing to https://ui.perfetto.dev/ and loading the json file.  You will get a screenshot like:

<img width="300" height="300" alt="ET-ETGlow-Perfetto-Screenshot" src="https://github.com/user-attachments/assets/2d2dfc3d-0bfd-482a-88b3-6cac0a0e23a7" />