code中各文件路径如下：
autodl-tmp/LLaMA-Factory/data/med_o1.json
autodl-tmp/LLaMA-Factory/data/dataset_info.jsonautodl-tmp/LLaMA-Factory/examples/train_qlora/qwen3_lora_sft_otfq.yaml
autodl-tmp/LLaMA-Factory/examples/inference/qwen3_lora_sft.yaml

其中qwen3_lora_sft.yaml是执行推理文件，指令如下：
llamafactory-cli chat examples/inference/qwen3_lora_sft.yaml

qwen3_lora_sft_otfq.yaml是训练入口配置文件，指令如下：
llamafactory-cli train examples/train_qlora/qwen3_lora_sft_otfq.yaml