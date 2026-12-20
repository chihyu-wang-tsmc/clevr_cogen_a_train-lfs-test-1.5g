---
dataset_info:
  features:
  - name: image
    dtype: image
  - name: problem
    dtype: string
  - name: solution
    dtype: string
  splits:
  - name: train
    num_bytes: 13236859465.0
    num_examples: 70000
  download_size: 13238305751
  dataset_size: 13236859465.0
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
---
