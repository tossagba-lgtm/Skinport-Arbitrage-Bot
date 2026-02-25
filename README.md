# 📉 Skinport & Steam Arbitrage Engine (2026 Edition)

A professional-grade market analysis tool built in Python. This engine identifies high-ROI flipping opportunities by scanning live prices across marketplaces while accounting for multi-tier platform fees.

## ✨ Core Features
* **Precision Math:** Automatically calculates net profit after the **15% Steam transaction tax** and **12% Skinport seller fee**.
* **Safety Filters:** Built-in protection against price manipulation (filters items where suggested price > 2.5x min price).
* **Liquidity Focus:** Specifically targets high-volume "Liquid" items (Cases, AK-47s, etc.) to ensure fast turnover.
* **Mobile Alerts:** Integrated **Discord Webhooks** for real-time notifications on your phone.
* **Visual Tracking:** Real-time progress tracking with `tqdm` and local `.csv` logging for performance history.

## 🛠 Tech Stack
* **Python 3.12+**
* **Pandas:** For high-speed data frame manipulation.
* **curl_cffi:** To bypass basic API bot-detection using Chrome-impersonation.
* **Discord API:** For remote webhook notifications.

## 🚀 Getting Started

1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/tossagba-lgtm/Skinport-Arbitrage-Engine.git](https://github.com/tossagba-lgtm/Skinport-Arbitrage-Engine.git)
    ```
2.  **Install Dependencies:**
    ```bash
    pip install pandas curl_cffi tqdm
    ```
3.  **Configure Webhook:**
    Open `scout.py` and paste your Discord Webhook URL into the `WEBHOOK_URL` variable.
4.  **Run the Engine:**
    ```bash
    python scout.py
    ```

## ⚖️ License
Distributed under the **MIT License**. See `LICENSE` for more information.

---
**Disclaimer:** *This tool is for educational and informational purposes. Market flipping involves risk; always verify deals manually before purchasing.*
