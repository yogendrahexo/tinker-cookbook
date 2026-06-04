sudo docker run -d -p 8080:8080 \
    -v /home/ubuntu/tinker-cookbook/tinker_cookbook/recipes/code_rl/sandbox_config/local.yaml:/root/sandbox/sandbox/configs/local.yaml \
    volcengine/sandbox-fusion:server-20250609

python -m tinker_cookbook.recipes.code_rl.train \
    model_name="Qwen/Qwen3-4B-Instruct-2507" \
    group_size=8 groups_per_batch=64 \
    learning_rate=4e-5 \
    lora_rank=32 \
    max_tokens=8192 \
    max_steps=120

    # added this only for eval after training
    load_checkpoint_path="tinker://984aa137-aa54-53fe-8851-dd6fe4793b7c:train:0/weights/000120" \
    max_steps=1