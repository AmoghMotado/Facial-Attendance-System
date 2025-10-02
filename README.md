# Face Recognition Attendance – Pro Upgrades

This build adds:
- ✅ Streamlit dashboard (charts, filters, CSV→Excel/PDF export)
- ✅ Multi-image encodings (per-person folder or flat files)
- ✅ Basic liveness detection (blink via eye-aspect-ratio)
- ✅ FastAPI backend for mobile/web integrations
- ✅ Analytics & optional Slack notifications

## Quickstart
```bash
pip install -r requirements.txt
# Put images into data/known/ (either: PersonName.jpg OR PersonName/<multiple images>)

python build_encodings.py

python recognize_and_mark.py   # press q to quit
```

### Streamlit dashboard
```bash
streamlit run app_streamlit.py
```

### FastAPI backend
```bash
uvicorn api.main:app --reload --host 0.0.0.0 --port 8000
# open http://127.0.0.1:8000/docs
```

### Exports
Use the Streamlit app to export **Excel** and **PDF**. Or via CLI:
```bash
python tools/export_reports.py --today --excel out.xlsx --pdf out.pdf
```

### Liveness
- Set `liveness.enabled: true` and `require_blink: true` in `config.yaml`.
- The app confirms a blink (EAR below threshold for a few consecutive frames) before marking attendance.
