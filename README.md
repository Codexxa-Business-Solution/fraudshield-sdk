# FraudShield — Real-Time UPI Fraud Detection SDK

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/npm/v/@codexxa/fraudshield-sdk" alt="npm version">
    <img src="https://img.shields.io/npm/dm/@codexxa/fraudshield-sdk" alt="npm downloads">
    <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
    <img src="https://img.shields.io/badge/XGBoost-LightGBM-red" alt="ML">
    <img src="https://img.shields.io/badge/FastAPI-green" alt="FastAPI">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>Real-Time UPI Fraud Detection System</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier AI/ML Development Company</p>
    <p>XGBoost • LightGBM • FastAPI • <10ms Inference • RBI Compliant</p>
  </p>
</div>

---

## 🎯 Key Features

- **Real-Time Detection** — Sub-10ms inference for live UPI transactions
- **ML Models** — XGBoost, LightGBM for fraud pattern detection
- **RBI Compliant** — Explainability reports for regulatory requirements
- **Synthetic Data Generation** — AI-powered fraud scenario training
- **Drift Detection** — Monitor model performance over time
- **API-First Design** — FastAPI endpoints for easy integration
- **Horizontal Scaling** — Handle 1M+ transactions/day
- **Alert Management** — Configurable alerts and webhooks
- **India UPI Focus** — Trained on Indian payment patterns

---

## 🔗 Live Demo & Documentation

| Resource | Link |
|----------|------|
| **Live Demo** | [codexxa.in/project-name-come-here](https://codexxa.in/project-name-come-here) |
| **Company Website** | [codexxa.in](https://codexxa.in) |
| **Full Documentation** | [docs.codexxa.in](https://docs.codexxa.in) |
| **AI/ML Solutions** | [codexxa.in/ai-ml-development](https://codexxa.in/ai-ml-development) |
| **Request Consultation** | [codexxa.in/contact](https://codexxa.in/contact) |

---

## 🚀 Quick Start

### Installation

```bash
pip install fraudshield-sdk

# Or with all dependencies
pip install fraudshield-sdk[all]

# For GPU acceleration
pip install fraudshield-sdk[gpu]
```

### Initialize FraudShield

```python
from fraudshield import FraudShield

# Initialize fraud detection system
fraud_detector = FraudShield(
    model_path="./models/fraud_model_xgboost.onnx",
    threshold=0.75,  # Fraud probability threshold
    explainability=True
)

# Or with pre-trained model
fraud_detector = FraudShield(
    provider="pretrained",  # Use Codexxa's pre-trained model
    api_key=os.getenv("FRAUDSHIELD_API_KEY")
)
```

---

## 📋 Core Features

### 1. Real-Time Transaction Scoring

```python
from fraudshield import FraudShield
import time

fraud_detector = FraudShield(
    model_path="./models/fraud_model.onnx",
    threshold=0.7
)

# Score a single transaction
transaction = {
    "transaction_id": "TXN-2024-001234",
    "amount": 50000,
    "sender_upi": "alice@upi",
    "receiver_upi": "bob@upi",
    "sender_bank": "HDFC",
    "receiver_bank": "ICICI",
    "sender_device": "android-12345",
    "timestamp": "2024-01-15T10:30:00",
    "location": {"lat": 19.0760, "lng": 72.8777},
    "device_velocity": 5.2,  # km/h
    "is_new_recipient": True,
    "hour_of_day": 10,
    "day_of_week": 1
}

start = time.time()
result = fraud_detector.score_transaction(transaction)
latency = (time.time() - start) * 1000

print(f"Transaction: {transaction['transaction_id']}")
print(f"Fraud Score: {result.fraud_score:.2%}")
print(f"Risk Level: {result.risk_level}")  # LOW, MEDIUM, HIGH, CRITICAL
print(f"Decision: {result.decision}")  # ALLOW, REVIEW, BLOCK
print(f"Latency: {latency:.2f}ms")

if result.risk_factors:
    print(f"Top Risk Factors:")
    for factor in result.risk_factors[:3]:
        print(f"  - {factor.name}: {factor.impact:.2%}")
```

### 2. Batch Transaction Processing

```python
# Process batch of transactions
transactions = [
    {"transaction_id": "TXN-001", "amount": 1000, "sender_upi": "user1@upi", ...},
    {"transaction_id": "TXN-002", "amount": 50000, "sender_upi": "user2@upi", ...},
    # ... more transactions
]

results = fraud_detector.score_batch(transactions)

print(f"Total: {results.total}")
print(f"Flagged: {results.flagged_count}")
print(f"Block Rate: {results.flagged_count / results.total:.2%}")
print(f"Avg Latency: {results.avg_latency_ms:.2f}ms")

# Filter high-risk transactions
high_risk = [r for r in results.results if r.risk_level in ['HIGH', 'CRITICAL']]
```

### 3. Transaction Alert Management

```python
# Configure alert webhooks
fraud_detector.set_alerts({
    "high_risk_webhook": "https://your-system.com/alerts/high",
    "critical_webhook": "https://your-system.com/alerts/critical",
    "slack_channel": "#fraud-alerts",
    "email_recipients": ["fraud-team@company.com"]
})

# Manual alert trigger
fraud_detector.trigger_alert(
    transaction_id="TXN-2024-001234",
    risk_level="CRITICAL",
    reason="Multiple high-risk indicators detected",
    metadata={"flagged_by": "rule_engine"}
)
```

### 4. Synthetic Fraud Data Generation

```python
from fraudshield import SyntheticFraudGenerator

generator = SyntheticFraudGenerator()

# Generate synthetic fraud scenarios for training
synthetic_data = generator.generate(
    count=10000,
    fraud_ratio=0.15,  # 15% fraudulent
    scenarios=[
        "account_takeover",
        "fake_merchant",
        "collateral_fraud",
        "velocity_explosion",
        "geographic_anomaly"
    ],
    seed=42
)

print(f"Generated {len(synthetic_data)} transactions")
print(f"Fraudulent: {sum(1 for t in synthetic_data if t['is_fraud'])}")
```

### 5. Model Retraining Pipeline

```python
from fraudshield import ModelTrainer

trainer = ModelTrainer(
    model_type="xgboost",
    feature_engineering=True
)

# Retrain with new data
retrain_result = trainer.retrain(
    training_data="./data/labeled_transactions.csv",
    validation_split=0.2,
    hyperparameter_tuning=True,
    target_metric="recall",  # Minimize false negatives
    metric_threshold=0.95
)

print(f"New Model Performance:")
print(f"  Precision: {retrain_result.precision:.3f}")
print(f"  Recall: {retrain_result.recall:.3f}")
print(f"  F1: {retrain_result.f1_score:.3f}")
print(f"  AUC: {retrain_result.auc:.3f}")

# Deploy new model
fraud_detector.update_model(retrain_result.model_path)
```

---

## 🏦 Real-World Use Cases

### Use Case 1: NBFC Loan Disbursement

```python
from fraudshield import FraudShield

fraud_detector = FraudShield(
    model_path="./models/ncfc_fraud_model.onnx",
    threshold=0.8
)

# Score loan disbursement
disbursement = {
    "disbursement_id": "DIS-2024-001",
    "customer_id": "CUST-12345",
    "amount": 500000,
    "tenure_months": 36,
    "interest_rate": 12.5,
    "customer_age": 35,
    "monthly_income": 150000,
    "employment_type": "salaried",
    "city": "Mumbai",
    "bank_account_age_days": 1825,
    "existing_loans": 2,
    "total_existing_emi": 45000,
    "bureau_score": 750
}

result = fraud_detector.score_transaction(disbursement)

if result.decision == "BLOCK":
    print(f"Loan Blocked - Fraud Score: {result.fraud_score:.2%}")
    print(f"Reason: {result.explanation}")
```

### Use Case 2: Payment Aggregator Integration

```python
from fraudshield import FraudShield

# Real-time UPI transaction scoring
fraud_detector = FraudShield(
    model_path="./models/upi_fraud_v2.onnx",
    threshold=0.75,
    latency_target_ms=10
)

# FastAPI endpoint integration
from fastapi import FastAPI

app = FastAPI()

@app.post("/v1/transactions/score")
async def score_transaction(transaction: Transaction):
    result = fraud_detector.score_transaction(transaction.dict())
    return {
        "transaction_id": transaction.transaction_id,
        "fraud_score": result.fraud_score,
        "decision": result.decision,
        "processing_time_ms": result.processing_time_ms
    }
```

### Use Case 3: Bank Account Opening

```python
# Detect fraudulent account opening attempts
fraud_detector = FraudShield(
    model_path="./models/account_opening_fraud.onnx",
    threshold=0.7,
    explainability=True
)

# Score account opening request
account_request = {
    "request_id": "ACC-REQ-2024-001",
    "aadhaar_number": "XXXX-XXXX-1234",
    "pan_number": "ABCDE1234F",
    "mobile_number": "+91-9876543210",
    "email": "user@gmail.com",
    "address": "Mumbai, Maharashtra",
    "device_fingerprint": "device-abc-123",
    "ip_address": "192.168.1.100",
    "is_new_device": True,
    "is_new_mobile": True,
    "is_new_email": True,
    "documents_uploaded": 3,
    "kyc_verified": True
}

result = fraud_detector.score_account_opening(account_request)
```

### Use Case 4: E-Commerce Fraud Prevention

```python
# Detect fraudulent orders
fraud_detector = FraudShield(
    model_path="./models/ecommerce_fraud.onnx",
    threshold=0.75
)

# Score order
order = {
    "order_id": "ORD-2024-001234",
    "customer_id": "CUST-456",
    "amount": 125000,
    "items": ["Laptop", "Mouse", "Keyboard"],
    "shipping_address": "Mumbai, Maharashtra",
    "billing_address": "Delhi",
    "addresses_match": False,
    "delivery_speed": "express",
    "payment_method": "COD",
    "first_order": True,
    "device_id": "device-xyz-789"
}

result = fraud_detector.score_order(order)

if result.decision == "BLOCK":
    # Auto-cancel order
    order_service.cancel_order(order["order_id"])
    print(f"Order blocked: {result.explanation}")
```

---

## 🔐 Architecture

### System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                  FRAUDSHIELD SYSTEM ARCHITECTURE                │
├──────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │  UPI/NBFC│───▶│   API    │───▶│  Feature │───▶│   ML     │ │
│  │  Client  │    │ Gateway  │    │Engineering│   │  Model   │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                        │        │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │  Alert   │◀───│ Decision │◀───│   NMS    │◀───│  Post-   │ │
│  │  System  │    │  Engine  │    │ (Top-K)  │    │ Process  │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │ Monitoring│   │   Model  │    │  Data    │    │ Synthetic│ │
│  │ Dashboard│   │ Retrain  │    │  Drift   │    │  Data    │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                 │
└──────────────────────────────────────────────────────────────────┘
```

### ML Models Supported

| Model | Use Case | Latency | Accuracy |
|-------|----------|---------|----------|
| **XGBoost** | High-volume real-time | <10ms | High |
| **LightGBM** | Very high volume | <5ms | High |
| **Random Forest** | Balanced | <15ms | Medium |
| **Neural Network** | Complex patterns | <20ms | Very High |

---

## 📊 SDK API Reference

### Initialization Options

```python
class FraudShieldConfig:
    model_path: str              # Path to ONNX model
    provider: str                 # 'local', 'pretrained'
    api_key: str                 # API key for cloud model
    threshold: float            # Fraud threshold (0.0-1.0)
    latency_target_ms: int      # Target inference latency
    explainability: bool         # Enable SHAP explanations
    device: str                  # 'cpu', 'cuda'
```

### Core Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `score_transaction()` | transaction | ScoreResult | Score single transaction |
| `score_batch()` | transactions | BatchResult | Batch scoring |
| `score_account_opening()` | request | AccountResult | Account opening fraud |
| `score_order()` | order | OrderResult | E-commerce fraud |
| `trigger_alert()` | alert_config | AlertResult | Manual alert |
| `update_model()` | model_path | UpdateResult | Model update |
| `get_stats()` | - | Stats | System statistics |

---

## 🛠️ Development

### Setup Development Environment

```bash
git clone https://github.com/Codexxa-Business-Solution/fraudshield-sdk.git
cd fraudshield-sdk

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
pip install fraudshield-sdk[all]

cp .env.example .env

pytest tests/
```

### Environment Variables

```bash
# .env
MODEL_PATH=./models/fraud_model.onnx
FRAUDSHIELD_API_KEY=your_api_key
FRAUD_THRESHOLD=0.75
LATENCY_TARGET_MS=10
ALERT_WEBHOOK_URL=https://your-webhook.com/alerts
```

---

## 📚 Related SDKs from Codexxa

| SDK | Description | Repository |
|-----|-------------|------------|
| **[DocuBot SDK](https://github.com/Codexxa-Business-Solution/docubot-sdk)** | RAG chatbot | [codexxa/docubot-sdk](https://github.com/Codexxa-Business-Solution/docubot-sdk) |
| **[VisionInspect SDK](https://github.com/Codexxa-Business-Solution/visioninspect-sdk)** | Defect detection | [codexxa/visioninspect-sdk](https://github.com/Codexxa-Business-Solution/visioninspect-sdk) |
| **[SpeakEasy SDK](https://github.com/Codexxa-Business-Solution/speakeasy-sdk)** | Voice AI | [codexxa/speakeasy-sdk](https://github.com/Codexxa-Business-Solution/speakeasy-sdk) |
| **[CropSense SDK](https://github.com/Codexxa-Business-Solution/cropsense-sdk)** | Agricultural AI | [codexxa/cropsense-sdk](https://github.com/Codexxa-Business-Solution/cropsense-sdk) |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **Fraud Detection ML** — Real-time transaction scoring
- **UPI/Payment AI** — NPCI, RBI compliance
- **Explainable AI** — SHAP for regulatory requirements
- **Model Monitoring** — Drift detection and retraining

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in/contact)
- **Email:** contact@codexxa.in

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>
