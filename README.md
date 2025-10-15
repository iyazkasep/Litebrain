# Litebrain
🧠 Advanced Machine Learning Framework in Python, Rust &amp; Go - A comprehensive ML library with scikit-learn-like API supporting classical ML and deep learning across three languages
# 🧠 LiteBrain

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Rust](https://img.shields.io/badge/Rust-1.70%2B-orange.svg)](https://www.rust-lang.org/)
[![Go](https://img.shields.io/badge/Go-1.20%2B-00ADD8.svg)](https://golang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**LiteBrain** is a powerful, multi-language machine learning framework that brings the simplicity of scikit-learn to Python, Rust, and Go. Built from scratch with performance and flexibility in mind.

## 🌟 Why LiteBrain?

- **🎯 Three Languages, One API**: Write ML code in Python, Rust, or Go with consistent interfaces
- **⚡ Performance**: Rust and Go implementations offer significant speed improvements over pure Python
- **🔬 Research & Production**: Easy prototyping in Python, deploy in Rust/Go for production
- **📚 Scikit-learn Compatible**: Familiar API for easy migration
- **🚀 Zero Dependencies**: Pure implementations with minimal external dependencies
- **🎓 Educational**: Clean, readable code perfect for learning ML internals

---

## 🚀 Quick Start

### Python
```bash
cd Litebrain/python
pip install -e .
import litebrain as lb

# Load and preprocess data
X, y = lb.datasets.load_data()
X_train, X_test, y_train, y_test = lb.model_selection.train_test_split(X, y)

# Scale features
scaler = lb.preprocessing.StandardScaler()
X_train = scaler.fit(X_train).transform(X_train)
X_test = scaler.transform(X_test)

# Train model
model = lb.linear_model.LogisticRegression(learning_rate=0.01, n_iterations=1000)
model.fit(X_train, y_train)

# Predict and evaluate
predictions = model.predict(X_test)
accuracy = lb.metrics.accuracy_score(y_test, predictions)
print(f"Accuracy: {accuracy:.4f}")
Rust
cd Litebrain/rust
cargo build --release
use litebrain::prelude::*;

fn main() -> Result<(), String> {
    // Load data
    let (X, y) = load_data();
    
    // Train model
    let mut model = LinearRegression::new(0.01, 1000);
    model.fit(&X, &y)?;
    
    // Predict
    let predictions = model.predict(&X)?;
    
    Ok(())
}
Go
cd Litebrain/go
go mod tidy
go run examples/train_linear.go
import "github.com/yourusername/litebrain/linear_model"

func main() {
    // Train model
    model := linear_model.NewLinearRegression(0.01, 1000)
    model.Fit(XTrain, yTrain)
    
    // Predict
    predictions, _ := model.Predict(XTest)
}
