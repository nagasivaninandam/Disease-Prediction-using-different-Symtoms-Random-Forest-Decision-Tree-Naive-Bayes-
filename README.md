
---

## 🧮 Workflow

1. **Data Preprocessing**
   - Imported CSV using Pandas  
   - Encoded target variable with numerical labels (0–40)  
   - Applied train-test split for validation  

2. **Model Training**
   - Trained **Decision Tree**, **Random Forest**, and **Naive Bayes** models using scikit-learn  
   - Computed accuracy and compared prediction consistency  

3. **User Interface (Tkinter)**
   - Dropdowns for selecting up to 5 symptoms  
   - Buttons to run predictions for each ML model  
   - Text boxes to display prediction results  

---

## 🛠️ Technologies Used

| Category | Tools |
|-----------|-------|
| **Programming** | Python 3.10 |
| **Libraries** | `pandas`, `numpy`, `scikit-learn`, `tkinter` |
| **ML Models** | Decision Tree, Random Forest, Naive Bayes |
| **Visualization** | Tkinter GUI widgets |
| **Dataset** | Custom healthcare dataset (`Prototype (1).csv`) |

---

## 🧑‍💻 How to Run the Project

1. **Install dependencies:**
   ```bash
   pip install numpy pandas scikit-learn
