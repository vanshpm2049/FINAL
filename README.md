# ♻️ Bintix Waste Analytics Dashboard

An interactive **Streamlit-based analytics dashboard** for visualizing and analyzing dry waste collection,
participation, segregation compliance, and environmental impact across cities and communities.

## 🚀 Features
- CSV upload–only workflow (no hardcoded data)
- 2D interactive Folium maps with rich popups
- Optional 3D PyDeck extruded maps (white background)
- KPI cards, trends, heatmaps, and analytics
- Community & City-level downloadable reports
- Designed for civic, municipal, and policy stakeholders

## 📁 Expected CSV Format
Required ID columns:
- `City`, `Community`, `Pincode`, `Latitude`, `Longitude`

Supported metrics (monthly):
- Tonnage  
- Trees Saved  
- CO2 Kgs Averted  
- Households Participation %  
- Segregation Compliance %  

Example column format:
```
Tonnage Apr 2025
Trees Saved Apr 2025
Households Participation % Apr 2025
```

## 🛠️ Installation
```bash
pip install -r requirements.txt
```

## ▶️ Run the App
```bash
streamlit run fac.py
```

## 🌍 Use Cases
- Urban waste management monitoring
- ESG & sustainability reporting
- Public policy & civic tech dashboards

---
Built with ❤️ using Streamlit, Folium, PyDeck, Plotly, and Pandas.
