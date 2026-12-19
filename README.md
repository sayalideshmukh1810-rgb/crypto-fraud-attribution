# Crypto Fraud Attribution (SIH 2026)
Risk-scoring Bitcoin/Ethereum wallets linked to scams.
- Data: ~180k BTC and ~28k ETH labelled wallets (benign vs. scam types)
- Model: Random Forest, 90% accuracy, 0.95 AUC
- Found and removed data leakage (collection-flag features)
Tech: Python, pandas, scikit-learn, XGBoost, Jupyter
