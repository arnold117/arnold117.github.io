---
layout: post
title: "Publication-Ready Scientific Figures in Python with SciencePlots"
description: "Using SciencePlots with Matplotlib to produce clean, journal-ready figures (updated for SciencePlots v2)."
date: 2021-06-19
last_updated: 2026-12-17
tags: [Research Tools, Python]
giscus_comments: true
author: Arnold
toc:
  sidebar: right
---

Clear figures often determine whether a reviewer immediately grasps your experimental results. While proprietary tools like MATLAB, OriginLab, and SPSS produce polished plots out of the box, Matplotlib's default styling needs noticeable tuning before it looks ready for a manuscript.

[SciencePlots](https://github.com/garrettj403/SciencePlots) is a lightweight collection of Matplotlib stylesheets tailored for scientific papers (including `science`, `ieee`, `nature`, and colorblind-safe palettes).

## Installation

Install the latest stable release from PyPI:

```bash
pip install SciencePlots
```

By default, SciencePlots uses LaTeX to render text and equations, so you will need a local TeX distribution (TeX Live on Linux, MacTeX on macOS, or MiKTeX on Windows). If you do not have LaTeX installed, you can add `'no-latex'` to the style list as shown below.

## Basic Usage (SciencePlots v2+)

> **Update note:** Starting with SciencePlots v2.0, you must explicitly `import scienceplots` so the stylesheets are registered with Matplotlib.

Apply a style globally:

```python
import matplotlib.pyplot as plt
import scienceplots

# Base scientific style
plt.style.use(['science'])

# IEEE format (note the list brackets; later styles override earlier ones)
plt.style.use(['science', 'ieee'])

# Without a local LaTeX installation
plt.style.use(['science', 'no-latex'])
```

## Before and After Comparison

Consider plotting a simple family of curves:

```python
import numpy as np
import matplotlib.pyplot as plt
import scienceplots

def model(x, p):
    return x ** (2 * p + 1) / (1 + x ** (2 * p))

x = np.linspace(0.75, 1.25, 201)
```

With default Matplotlib settings:

```python
fig, ax = plt.subplots()
for p in [10, 15, 20, 30, 50, 100]:
    ax.plot(x, model(x, p), label=p)
ax.legend(title='Order')
ax.set(xlabel='Voltage (mV)', ylabel=r'Current ($\mu$A)')
ax.autoscale(tight=True)
fig.savefig('default.jpg', dpi=300)
```

![Default Matplotlib output](/assets/img/post/2021/06/20/fig.jpg){: style="max-width: 100%; height: auto;" }

Using `plt.style.context(['science'])` keeps the styling scoped cleanly to a single figure:

```python
with plt.style.context(['science']):
    fig, ax = plt.subplots()
    for p in [10, 15, 20, 30, 50, 100]:
        ax.plot(x, model(x, p), label=p)
    ax.legend(title='Order')
    ax.set(xlabel='Voltage (mV)', ylabel=r'Current ($\mu$A)')
    ax.autoscale(tight=True)
    fig.savefig('science_style.jpg', dpi=300)
```

![SciencePlots styled output](/assets/img/post/2021/06/20/fig1.jpg){: style="max-width: 100%; height: auto;" }

Inward ticks, serif typography, and restrained line weights make the figure immediately closer to journal standards—without maintaining dozens of manual `rcParams` lines in every script. See the [SciencePlots repository](https://github.com/garrettj403/SciencePlots) for additional presets (`nature`, `scatter`, `grid`, and color-cycle variants).
