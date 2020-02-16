# Gene Co-expression Analysis

We firstly download and access the mRNAseq data.
```python
from biolearns.dataset.TCGA import TCGACancer

brca = TCGACancer('BRCA')
mRNAseq = brca.mRNAseq
```

mRNAseq data is noisy. We filter out 50% of genes with lowest mean values, and then filter out 50% remained genes with lowest variance values.

```python
from biolearns.preprocessing.filter import expression_filter
mRNAseq = expression_filter(mRNAseq, meanq = 0.5, varq = 0.5)
```

We then use lmQCM class to create an lmQCM object ```lobj```.

The gene co-expression analysis is performed by simply call the ```fit()``` function.

```python
from biolearns.coexpression.lmQCM import lmQCM

lobj = lmQCM(mRNAseq)
clusters, genes, eigengene_mat = lobj.fit()
```
