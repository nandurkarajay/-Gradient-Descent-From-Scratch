# Gradient Descent Regressor (GDRegressor)

## 📌 Overview
Gradient Descent is an **optimization algorithm** that helps us find the best-fit line for regression by minimizing error (loss).  
Here, we build our own `GDRegressor` to learn slope (**m**) and intercept (**b**).

---

# Math Behind Gradient Descent
- Loss Function (Mean Squared Error):
- Loss = (1/n) * Σ (y - (mx + b))²
- Update Rules:
m = m - learning_rate * (∂Loss/∂m)
b = b - learning_rate * (∂Loss/∂b)


## Project Structure
- `GDRegressor.py` → Custom gradient descent implementation  
- `requirements.txt` → Dependencies  
- `README.md` → Documentation  

---

##  How to Run
```bash
# Install dependencies
pip install -r requirements.txt

# Run the regressor
python GDRegressor.py


