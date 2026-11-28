# 🤝 Contributing to AegisAI v2

Thank you for your interest in contributing to **AegisAI**! Whether you're fixing a bug, adding a venue preset, improving the React Control Room, or extending the Crowd Physics engine, your help is welcome.

---

## 🌟 Ways to Contribute

- Pick up an open issue labeled **`good-first-issue`** in the [Issues tab](https://github.com/pratheep537/AegisAI/issues)
- Report bugs or propose features by opening a clear, reproducible issue
- Improve documentation, tests, or multi-venue presets in `backend/config/presets/`

---

## ⚙️ Local Development Setup

### 1. Prerequisites
- **Python 3.12+** (or 3.11+)
- **Node.js 20+** & **npm**
- **Git**

### 2. Fork & Clone

```bash
git clone [https://github.com/](https://github.com/)<your-username>/AegisAI.git
cd AegisAI
git remote add upstream [https://github.com/pratheep537/AegisAI.git](https://github.com/pratheep537/AegisAI.git)
```

### 3. Install Dependencies

```bash
# Backend + lint & test tools
pip install -r requirements.txt ruff pytest httpx

# Frontend
cd frontend
npm install
cd ..
```

*(Optional — only needed if you are testing live video detection locally)*:

```bash
pip install ultralytics onnx onnxslim
python backend/vision/export_model.py
```

---

## 🔀 Branch & Pull Request Workflow

The `main` branch is protected — all changes must go through a Pull Request with passing CI checks (`backend-check` and `frontend-check`).

1. **Sync `main` and create a feature branch:**
   ```bash
   git checkout main
   git pull upstream main
   git checkout -b feat/short-description
   ```
   Use clear branch prefixes: `feat/`, `fix/`, `docs/`, `test/`, or `chore/`.

2. **Make your changes** and keep each PR focused on a single issue or feature.

3. **Run all 4 local CI checks before pushing:**
   ```bash
   # Backend checks
   ruff check backend/ tests/
   pytest tests/ -v

   # Frontend checks
   cd frontend
   npm run lint
   npm run build
   cd ..
   ```

4. **Commit and push to your branch:**
   ```bash
   git add -A
   git commit -m "feat(scope): short summary of what changed"
   git push -u origin feat/short-description
   ```

5. **Open a Pull Request** against `pratheep537/AegisAI:main`:
   - Link the issue in your PR description (e.g., `Closes #10`)
   - Briefly list what changed and how you verified it
   - Confirm both **`backend-check`** and **`frontend-check`** pass in GitHub Actions

---

## 🧭 Code & Design Guidelines

- **Privacy-First:** Never add facial recognition, biometric storage, or external telemetry tracking.
- **Lightweight Runtime:** Keep `requirements.txt` free of heavy training frameworks (PyTorch and Ultralytics stay out of runtime).
- **Fixed 1-Page UI:** Keep the Control Room (`frontend/src/App.jsx`) locked inside a single viewport (`h-screen overflow-hidden`) with zero page-level vertical scrolling.
- **Tests:** Add or update `pytest` tests in `tests/` whenever modifying backend physics or API routes.

---

## 📄 License

By contributing to AegisAI, you agree that your contributions will be licensed under the **GNU Affero General Public License v3.0 (`GNU AGPL-3.0`)**.