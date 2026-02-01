# 📁 `config/` Directory

This folder is intended for **project/package configuration files**.

Keeping configurations in a dedicated directory improves maintainability, allows separation between environments (e.g., development, testing, production), and keeps the codebase clean and modular.

---

## ✅ Recommended Structure

```text
config/
├── base.yaml          # Default or global settings
├── dev.yaml           # Development environment settings
├── prod.yaml          # Production environment settings
└── __init__.py        # Allows this folder to be imported as a Python module
```

#### Files may be ```.yaml```, ```.json```, ```.toml```, or ```.py```, depending on project preferences.

