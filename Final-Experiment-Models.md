**Final Experiment Models**

### Constants:

- Machine type: GCP n1-highmem-8 (8 vCPUs, 52 GB memory) for small network, GCP n1-highmem-16 (16 vCPUs, 104 GB memory) for large network
- Num training rounds: 800	
- Batch size: 16
- Max seq len: 20
- Max samples: 5k
- Client epochs per round: 1
- Vocab size: 10k
- Embedding dim: 100 for small network, 300 for large network
- RNN units: 256 for small network, 512 for large network
- Validation set: 20k
- Test set: 5M

**Note:** Test set prediction comes from model saved after training round with best validation set performance

**Note:** Notebook to script command and nohup:
- jupyter nbconvert --to script name_of_notebook.ipynb 
- nohup python script name_of_notebook.py

### 00 Baseline: 

- Random embedding
- No full network pretraining

### 01 Pretrained embeddings:

- Pretrained embedding
- No full network pretraining

### 10 Pretrained model:

- Random embedding
- Pretrained full network

### 11 Pretrained embedding and pretrained model

- Pretrained embedding
- Pretrained full network

