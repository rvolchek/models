# models

Kubeflow Pipelines that train and serve small models on a single-node k3s cluster.
The cluster is defined in [k8s-cluster-experimentation](https://github.com/rvolchek/k8s-cluster-experimentation).

## nanogpt-stoics-canary

A nanoGPT-sized GPT-2 model, trained and served by one pipeline with four steps:

1. Data preparation: turn text into tokens.
2. Training: train the model on the GPU.
3. Packaging: save the model in Hugging Face format to the pipeline's artifact store (SeaweedFS).
4. Deployment: serve the saved model with a KServe LLMInferenceService (vLLM).

The pipeline is defined in `nanogpt_training_pipeline.py`.
The notebook `nanogpt_training_pipeline.ipynb` imports it, submits it from a JupyterLab workspace (Kubeflow Workspaces) on the cluster, and checks the result.

## Layout

```
models/
├── README.md
├── .gitignore
├── .claude/
│   └── check                            runs the tests before a commit
└── nanogpt-stoics-canary/
    ├── nanogpt_training_pipeline.ipynb  submits and checks the pipeline
    ├── nanogpt_training_pipeline.py     the 4 steps wired together
    ├── components/
    │   ├── prep_data.py                 step 1: text to tokens
    │   ├── train.py                     step 2: train on the GPU
    │   ├── package.py                   step 3: save the model to SeaweedFS
    │   └── deploy.py                    step 4: serve it with KServe
    └── tests/
        └── test_pipeline.py             checks the steps, their order and the GPU request
```

## Cluster requirements

- Kubeflow 26.10 with Pipelines, Workspaces and KServe.
- The JupyterLab WorkspaceKind grants `kubeflow-pipelines-edit` and labels pods `access-ml-pipeline: "true"`.
- The `access-ml-pipeline` PodDefault exists in the profile namespace.
- An NVIDIA GPU is schedulable as `nvidia.com/gpu`.
