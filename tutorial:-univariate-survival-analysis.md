# Univariate survival analysis

We firstly download and access the mRNAseq data. Use breast cancer as an example.
```python
from biolearns.dataset.TCGA import TCGACancer

brca = TCGACancer('BRCA')
mRNAseq = brca.mRNAseq
```

We import logranktest from survival subpackage. Choose gene "ABLIM3" as the univariate input.
```python
from biolearns.survival import logranktest

r = mRNAseq.loc['ABLIM3',].values
```

We find the intersection of univariate, time, and event data
```python
bcd_m = [b[:12] for b in mRNAseq.columns]
bcd_p = [b[:12] for b in clinical.index]
bcd = np.intersect1d(bcd_m, bcd_p)

r = r[np.nonzero(np.in1d(bcd, bcd_m))[0]]
t = brca.overall_survival_time[np.nonzero(np.in1d(bcd, bcd_p))[0]]
e = brca.overall_survival_event[np.nonzero(np.in1d(bcd, bcd_p))[0]]
```

We perform log-rank test:

```python
logrank_results, fig = logranktest(r[~np.isnan(t)], t[~np.isnan(t)], e[~np.isnan(t)])
test_statistic, p_value = logrank_results.test_statistic, logrank_results.p_value
```

The output figure looks like:

![](https://github.com/huangzhii/biolearns/blob/master/figures/survival_plot_BRCA_ABLIM3.png)