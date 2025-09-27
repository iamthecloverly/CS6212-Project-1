# CS6212 Project 1: Asymptotic Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zARH6cV5RtFGNa5VItnLURrpGRVRFLje?usp=sharing)

---

## ## Project Overview

This project provides a thorough analysis of the time complexity for a given algorithm, as required for the CS6212 course. The analysis is conducted through two main approaches:
1.  **Theoretical Analysis**: Deriving the Big O notation by mathematically analyzing the algorithm's loops.
2.  **Experimental Analysis**: Measuring the algorithm's real-world runtime using a Python script and comparing the results against the theoretical model.

---

## ## Algorithm Analyzed

The following Java code snippet (Option 2) was the subject of this analysis:

```java
int j = 2;
while (j < n) {
  int k = 2;
  while (k < n) {
    Sum += a[k]*b[k];
    k = k * sqrt(k);
  }
  j += j/2;
}