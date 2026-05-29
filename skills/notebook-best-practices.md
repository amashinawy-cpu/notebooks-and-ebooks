# Notebook Best Practices Skill

## Overview
Comprehensive guidelines for creating high-quality, maintainable, and reproducible notebooks following industry standards.

## Core Principles

### 1. Reproducibility
**Goal**: Anyone should be able to run your notebook and get identical results.

Implementation:
- Fixed random seeds at the beginning
- Document all dependencies with versions
- Use relative paths, not absolute paths
- Clear all outputs before sharing
- Provide sample data

```python
# Best Practice Example
import numpy as np
import pandas as pd

RANDOM_SEED = 42
np.random.seed(RANDOM_SEED)

DATA_DIR = "./data"
OUTPUT_DIR = "./output"
```

### 2. Clarity & Documentation
**Goal**: Code should be self-explanatory; documentation should tell the "why".

```python
# ❌ Poor
x = df['col'].mean()  # Calculate mean

# ✅ Good
# Use mean imputation instead of removing nulls
mean_value = df['price'].mean()
df['price'].fillna(mean_value, inplace=True)
```

### 3. Cell Execution Order Independence
**Goal**: Cells should run independently without hidden dependencies.

```python
# ✅ Good: Self-contained
import pandas as pd
df = pd.read_csv('data.csv')
print(f"Loaded {len(df)} rows")
```

### 4. Performance & Efficiency
- Cache expensive computations
- Use vectorization over loops
- Estimate execution time
- Provide progress indicators

### 5. Error Handling & Validation
```python
def load_data(filepath):
    if not os.path.exists(filepath):
        raise FileNotFoundError(f"Data file not found: {filepath}")
    
    df = pd.read_csv(filepath)
    if df.empty:
        raise ValueError("Loaded dataframe is empty")
    return df
```

## Code Quality Standards

### Docstring Format
```python
def analyze_sentiment(texts: list[str], model: str = 'default') -> dict:
    """
    Analyze sentiment of text documents.
    
    Args:
        texts: List of text strings to analyze
        model: Sentiment model to use
    
    Returns:
        Dictionary with sentiment scores
    """
    if not texts:
        raise ValueError("texts cannot be empty")
    return results
```

### Type Hints
```python
from typing import Dict, Tuple
def process_data(df: pd.DataFrame, threshold: float = 0.5) -> Tuple[pd.DataFrame, Dict]:
    pass
```

## Visualization Best Practices

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 6)
```

Accessibility:
- Use colorblind-friendly palettes
- Include clear titles and axis labels
- Use legends when needed
- Ensure adequate contrast

## Common Pitfalls

### 1. Out-of-Order Execution
**Problem**: Cells work sequentially but fail individually
**Solution**: Add imports to each cell, test with kernel restart

### 2. Magic Numbers
**Problem**: Hard-coded values scattered throughout
**Solution**: Use configuration dictionary at top

### 3. Absolute Paths
**Problem**: Only works on one machine
**Solution**: Use relative paths with pathlib

```python
from pathlib import Path
PROJECT_DIR = Path(__file__).parent
DATA_DIR = PROJECT_DIR / 'data'
df = pd.read_csv(DATA_DIR / 'file.csv')
```

## Pre-Sharing Checklist

- [ ] Clear all cell outputs
- [ ] Restart kernel and run all cells top-to-bottom
- [ ] Remove debugging code
- [ ] Add markdown explanations
- [ ] Include requirements.txt
- [ ] Test data access
- [ ] Verify reproducibility
- [ ] No hardcoded paths or secrets

## Version Control Best Practices

```bash
# Use nbstripout to remove outputs
nbstripout notebook.ipynb

# Include .gitignore
*.ipynb_checkpoints
__pycache__/
.DS_Store
*.pyc
data/large_files/
```

## Requirements File Template

```
pandas==1.5.3
numpy==1.24.3
scikit-learn==1.3.0
matplotlib==3.7.1
seaborn==0.12.2
jupyter==1.0.0
```
