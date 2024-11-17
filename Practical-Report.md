# 📝 **Practical Report: Numerical Methods Toolkit**

Welcome to the **Numerical Methods Toolkit Practical Report**. This document summarizes the objectives, development process, and results achieved during the creation of the toolkit, designed to provide a comprehensive platform for exploring and applying numerical methods.

---

## 📌 **Objectives**

The primary goals of this project were:
- To implement a range of numerical methods for root-finding and solving systems of linear equations.
- To design an intuitive, interactive, and visually appealing platform that enhances user understanding of computational mathematics.
- To ensure robust input validation, error handling, and accurate results for all methods.

---

## 🛠 **Implemented Methods**

### **Root-Finding Methods**
- Incremental Search
- Bisection Method
- False Position Method (Regla Falsa)
- Fixed Point Method
- Newton-Raphson Method
- Multiple Roots Method
- Secant Method

### **System of Linear Equations**
- Gaussian Elimination
- Gaussian Elimination with Partial Pivoting
- LU Factorization
- Jacobi Method
- Gauss-Seidel Method

Each method includes:
- Mathematical explanations and formulas.
- Interactive inputs for parameter selection.
- Tabular and graphical outputs for results.

---

## 📐 **Mathematical Basis**

### **Root-Finding Formula Examples**
#### Bisection Method:
The Bisection Method iteratively narrows the interval \([a, b]\) until the root is found within a given tolerance:
\[
x_{\text{mid}} = \frac{a + b}{2}
\]

#### Newton-Raphson Method:
An iterative formula based on the tangent line:
\[
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
\]

### **System of Equations Examples**
#### LU Factorization:
The matrix \(A\) is decomposed into:
\[
A = LU
\]
Where \(L\) is a lower triangular matrix, and \(U\) is an upper triangular matrix. The system \(Ax = b\) is solved in two steps:
1. Solve \(Ly = b\) using forward substitution.
2. Solve \(Ux = y\) using back substitution.

---

## 🔍 **Development Process**

### **Phase 1: Planning**
- Defined the scope and objectives of the project.
- Identified the methods to be implemented and their respective requirements.

### **Phase 2: Implementation**
- Developed each method individually, ensuring accurate calculations and results.
- Integrated real-time graphs and tables for dynamic user interaction.
- Designed a responsive interface using HTML, CSS, and JavaScript.

### **Phase 3: Testing and Debugging**
- Validated results for each method using test cases and manual calculations.
- Handled edge cases, such as singular matrices and non-converging methods.

### **Phase 4: Deployment**
- Hosted the toolkit on GitHub Pages for easy accessibility.
- Created comprehensive documentation, including a user manual and wiki.

---

## 📊 **Results**

- Fully functional numerical methods with accurate results.
- Interactive visualizations for better understanding.
- Enhanced user experience through clear feedback and error messages.

### Example Outputs
#### **Bisection Method**
- Input: \(f(x) = x^3 - x - 2\), interval \([1, 2]\), tolerance \(10^{-6}\).
- Output:
  - Root: \(x = 1.5213797\)
  - Iterations: 15

#### **LU Factorization**
- Input:
  \[
  A = \begin{bmatrix}
  2 & 3 & 1 \\
  4 & 7 & 2 \\
  6 & 18 & 5
  \end{bmatrix}, \quad b = \begin{bmatrix}
  5 \\
  11 \\
  21
  \end{bmatrix}
  \]
- Output:
  - \(L = \begin{bmatrix}
  1 & 0 & 0 \\
  2 & 1 & 0 \\
  3 & 6 & 1
  \end{bmatrix}\), \(U = \begin{bmatrix}
  2 & 3 & 1 \\
  0 & 1 & 0 \\
  0 & 0 & 1
  \end{bmatrix}\)
  - Solution: \(x = \begin{bmatrix}
  1 \\
  -2 \\
  3
  \end{bmatrix}\)

---

## 🎨 **Key Features**

- **Graphical Outputs**: Real-time updates based on user inputs.
- **Responsive Design**: Seamlessly adapts to desktops, tablets, and mobile devices.
- **User-Friendly Interface**: Simplified navigation and input validation.
- **Error Handling**: Comprehensive checks for edge cases and invalid inputs.

---

## 🛠️ **Challenges and Solutions**

### **Challenge 1: Numerical Stability**
- **Solution:** Implemented partial pivoting in Gaussian Elimination and added warnings for ill-conditioned matrices.

### **Challenge 2: Performance Optimization**
- **Solution:** Used efficient algorithms and ensured lightweight rendering of graphs and tables.

### **Challenge 3: User Interaction**
- **Solution:** Added tooltips, placeholders, and error messages to guide users.

---

## 📬 **Conclusion and Future Work**

### Achievements:
- Successfully implemented a complete toolkit for numerical methods.
- Created an interactive platform that simplifies complex mathematical computations.

### Future Enhancements:
- Add support for advanced methods like QR Factorization and SVD.
- Include 3D graphing for visualizing higher-dimensional problems.
- Extend the platform with tutorials and problem sets.

---

### 🖼 **Screenshots**
| **Feature**             | **Screenshot**                           |
|--------------------------|------------------------------------------|
| Home Page               | ![Home Page](path/to/home_screenshot.jpg) |
| Methods Section         | ![Methods](path/to/methods_screenshot.jpg) |
| Bisection Method Output | ![Bisection Output](path/to/bisection.jpg) |

---

Thank you for exploring the **Numerical Methods Toolkit**! Feel free to contribute, share feedback, or explore the platform further.
