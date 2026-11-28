# AFT-Invest

**Internes Labor:** ein Trading-Bot für Devisen, der mit Machine Learning entscheidet, ob sich ein Trade lohnt. 🧪 Version 0.1, Repo privat.

> **Ehrlicher Stand:** Die Pipeline funktioniert und ist getestet. **Einen Vorteil am Markt hat der Bot noch nicht.** Alle bisher getesteten Strategien verlieren nach Kosten Geld. Darum handelt der Bot **nicht mit echtem Geld**, nur auf einem Paper-Konto. Nichts hier ist eine Anlageempfehlung.

## Was er kann

- **Kursdaten** automatisch laden und auf Stunden-, 4-Stunden- und Tageskerzen umrechnen
- **23 Merkmale** aus den Kursen (Renditen, RSI, ATR, EMA-Abstände, Kerzenform, Tageszeit)
- **Triple-Barrier-Labels:** Wird das Kursziel vor dem Stop Loss erreicht?
- **Zwei LightGBM-Modelle** (Long und Short), alle 6 Monate neu trainiert (Walk-Forward)
- **Backtest Kerze für Kerze** mit Spread, Kommission, Slippage und 1 % Risiko pro Trade
- **Entwicklung und Holdout getrennt**, damit nichts schöngerechnet wird
- **Cloud-Bot** in GitHub Actions: sucht jede Woche Strategien über 16 Märkte, führt ein Paper-Konto
- **AftReporter** für MetaTrader 5: meldet Konto und Trades, handelt nicht selbst
- **Dashboard** auf Vercel mit TradingView-Charts, Strategie-Labor, Login mit 2FA

## Aufbau

```mermaid
flowchart LR
    A[Kursdaten] --> B[Merkmale & Labels]
    B --> C[LightGBM<br/>Walk-Forward]
    C --> D[Backtest<br/>mit Kosten]
    D --> G[(Supabase)]
    F[MetaTrader 5<br/>AftReporter] --> G
    G --> H[Dashboard<br/>Vercel]
```

## Warum ein Labor

AFT-Invest ist ein Lernprojekt: saubere Methodik (Walk-Forward, Holdout, echte Kosten) statt schöner Backtest-Kurven. Was dabei an Wissen entsteht, soll später als Kurs («Invest Guide») bei [Knowledge Forge](Knowledge-Forge) einfliessen.
