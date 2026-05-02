**Example:**

```
counter++
```

Not atomic → wrong result

**Exploitation**
- **TOCTOU (Time Of Check → Time Of Use)**
- Example:
    - Check file permissions → attacker swaps file before use