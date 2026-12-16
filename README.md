## This fork

This is a fork of [OpenNHM/AvaFrame](https://github.com/OpenNHM/AvaFrame). Its `probe` branch ran the com1DFA simulations of the ProBE debris-flow campaign, about 4.4 billion simulations. The campaign is finished and no more runs are planned, so the fork is **frozen at the tag [`probe-maxi-final`](https://github.com/skerlakanalytics/AvaFrame/tree/probe-maxi-final)**.

What the `probe` branch adds on top of AvaFrame:

- Parquet export of the peak fields (`in2Trans/parquetUtils.py`)
- Config flags that skip outputs that large batches do not need
- Robustness fixes for small release areas and the stop-criterion report
- A Dockerfile and a `uv.lock` for reproducible worker images

Changes that are useful to others are offered upstream. They are prepared as draft pull requests and issues in this fork first, against the upstream tag 2.2.1. Overview: [issue #8](https://github.com/skerlakanalytics/AvaFrame/issues/8).

For everything else, use upstream AvaFrame.

---

**The AvaFrame documentation is hosted on ReadTheDocs: http://docs.avaframe.org**

All details about installation, running etc can be found there.

### Tests

[<img src="https://readthedocs.org/projects/avaframe/badge/?version=latest">](http://docs.avaframe.org/en/latest/)

[![Maintainability](https://qlty.sh/badges/61301001-b02c-4706-9603-bc0bb1269b58/maintainability.svg)](https://qlty.sh/gh/avaframe/projects/AvaFrame)

[![Code Coverage](https://qlty.sh/badges/61301001-b02c-4706-9603-bc0bb1269b58/test_coverage.svg)](https://qlty.sh/gh/avaframe/projects/AvaFrame)

### License

Licensed with [![European Public License EUPL](https://img.shields.io/badge/license-EUPL-green.png)](https://git.avaframe.org/AvaFrame/AvaFrame/src/branch/master/LICENSE.txt)

### To cite

[![DOI](https://zenodo.org/badge/281922740.svg)](https://zenodo.org/badge/latestdoi/281922740)
