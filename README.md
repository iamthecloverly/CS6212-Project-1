# CS6212 Project 1: Asymptotic Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zARH6cV5RtFGNa5VItnLURrpGRVRFLje?usp=sharing)

**Quick start:** Click the **Open in Colab** badge above → in Colab choose **Runtime → Run all**.

---

## Overview

This project analyzes the time complexity of the following algorithm via:

1. **Theoretical Analysis** — derive asymptotics using loop-growth reasoning.  
2. **Experimental Analysis** — benchmark runtime for multiple `n` and compare against the theoretical model (plot + results table).

**Notebook outputs:**
- Console summary for each `n`
- Plot: Theoretical vs. Experimental
- Clean table you can paste into your report

---

## Algorithm (Option 2)

```java
int j = 2;
while (j < n) {
  int k = 2;
  while (k < n) {
    Sum += a[k] * b[k];
    k = k * sqrt(k);
  }
  j += j / 2;
}
