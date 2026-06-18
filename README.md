# Logic Insight: Interactive Constraint Solver

## Overview
Logic Insight is an interactive constraint solver built to demonstrate the functioning of the Davis–Putnam–Logemann–Loveland (DPLL) algorithm, a fundamental method in propositional logic and satisfiability problems. The tool also incorporates information-theoretic metrics to provide deeper insights into constraint satisfaction problems. With a focus on usability, Logic Insight offers a clean and minimalistic design for users to input logical formulas, solve them, and toggle additional metrics for analysis.

## Features
- **CNF Formula Input**: Enter logical formulas in Conjunctive Normal Form (CNF) for evaluation.
- **DPLL Algorithm**: Solves the input formula, showcasing the solution or indicating unsatisfiability.
- **Information-Theoretic Metrics**: Toggle the display of metrics related to the solution process to gain deeper insights.
- **Intuitive Interface**: Minimalist UI design with clear sections for formula input, solution display, and metrics.

## How to Run
1. **Download or Clone the Repository**:
   ```
   git clone https://github.com/your-username/logic-insight.git
   ```

2. **Open the Application**:
   - Navigate to the project folder.
   - Open the `index.html` file in your preferred web browser.

   No additional setup or server is required. The application runs entirely in the browser.

## Controls
### Formula Input Field
- **Location**: At the top of the page under the label "Enter CNF Formula."
- **Functionality**: Allows you to input a logical formula.
- **Example Input**: 
  ```
  (A OR B) AND (NOT A OR C)
  ```
- **Effect**: Updates the internal state with the provided formula. The formula is then used for computation when the "Solve" button is clicked.

### Solve Button
- **Location**: Below the formula input field.
- **Functionality**: Solves the entered formula using the DPLL algorithm.
- **Effect**: Displays the solution in the "Solution" section. If the formula is unsatisfiable, the system will notify the user.

### Metrics Toggle
- **Location**: Next to the "Solve" button.
- **Functionality**: Toggles the display of information-theoretic metrics associated with the solving process.
- **Effect**: Shows or hides the metrics panel.

## What it Demonstrates
1. **DPLL Algorithm**: A well-known propositional logic solver. The tool demonstrates its application to solve Boolean Satisfiability Problems (SAT).
2. **Information-Theoretic Metrics**: Insights into the computational process of solving SAT problems.
3. **Interactive UI**: Hands-on interaction for better understanding of how logical formulas are resolved.
4. **Real-Time Feedback**: Receive immediate visual feedback for the input and the results, making the learning process more engaging and intuitive.

## Example Walkthrough
1. Enter a CNF formula in the input field, e.g.,
   ```
   (A OR B) AND (NOT A OR C)
   ```
2. Click the "Solve" button to run the DPLL algorithm.
3. View the solution in the "Solution" section. For the example above, you might see something like:
   ```
   Solution: { "A": true, "B": false, "C": true }
   ```
4. Click the "Toggle Metrics" button to view information-theoretic metrics such as entropy or branch factor, providing additional analysis of the solution process.

## Notes
- The project currently provides a mocked implementation of the DPLL algorithm for demonstration purposes. The actual algorithm execution and more advanced metrics can be implemented in future iterations.
- Ensure that the input formula is in a valid CNF format; otherwise, the solver may fail to produce a meaningful result.

## Technical Details
- **Tech Stack**: Pure HTML, CSS, and JavaScript for simplicity and accessibility.
- **Design System**: Minimalistic design leveraging CSS custom properties for colors, spacing, and typography.
- **State Management**: Maintains internal state for the formula, solution, and metrics visibility.

## Contribution
Contributions are welcome! If you have ideas to improve the DPLL algorithm implementation, enhance the visualization, or add new features, feel free to submit a pull request.

## License
This project is licensed under the MIT License. See the LICENSE file for details.
