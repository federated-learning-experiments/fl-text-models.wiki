### Constants:

	- Machine type: GCP n1-highmem-8 (8 vCPUs, 52 GB memory)

	- Num training rounds: 800	
	- Batch size: 16
	- Max seq Len: 20
	- Max samples: 5k
	- Vocab size: 10k
	- Embedding dim: 100
	- RNN units: 256
	
	- Validation set: 20k
	- Test set: 100k

	- Note: test set prediction comes from model saved after training round with best validation set performance

- **00 Baseline:** 

	- Random embedding
	- no full network pretraining

- **01 Pretrained embeddings:**

	- Pretrained embedding
	- No full network pretraining

- **10 Pretrained model:**

	- Random embedding
	- Pretrained full network

- **11 Pretrained embedding and pretrained model**

	- Pretrained embedding
	- Pretrained full network


