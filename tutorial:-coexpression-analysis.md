# Gene Co-expression Analysis

```python
from biolearns.dataset.TCGA import TCGACancer

brca = TCGACancer('BRCA')
mRNAseq = brca.mRNAseq
clinical = brca.clinical
```
```python
from biolearns.coexpression.lmQCM import lmQCM
from biolearns.preprocessing.filter import expression_filter

mRNAseq = expression_filter(mRNAseq, meanq = 0.5, varq = 0.5)
lobj = lmQCM(mRNAseq)
clusters, genes, eigengene_mat = lobj.fit()
```
