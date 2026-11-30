# Advanced Calculator (BSCS 2-D, CCS Edition)

A single-file web-based advanced expression calculator built for the Data Structures and Algorithms (DSA) final project by BSCS 2-D students at the College of Computer Studies, Gordon College.

Built with AI assistance.

## Features
- **Expression Engine**: Custom tokenizer, recursive-descent parser, and AST evaluator supporting standard operator precedence and implicit multiplication.
- **BigInt Precision**: Exact integer arithmetic for large factorials (up to 1000!), summations, and products, with scientific notation for very large outputs.
- **Operations**: Basic arithmetic, modulo (`mod` / `%`), integer floor division, exponents (`^`), square/cube roots, logarithms (`log`, `log2`, `ln`), `floor`, `ceil`, `round`, `int`, `abs`, `min`, `max`, and factorials (`n!`).
- **Summation and Product Builder**: Interactive builder and parser support for single and double summation and product notation.
- **Variables and History**: Store and reuse registers `A` through `D`, recall `Ans`, browse the last 50 calculations, copy results, and switch between light and dark mode.
- **Documentation**: Full project documentation is available in [docs/Advanced_Calculator_Documentation.pdf](docs/Advanced_Calculator_Documentation.pdf).

## Tech Stack
- HTML5
- CSS3 (CSS custom properties for light and dark themes)
- Vanilla JavaScript (BigInt + 64-bit floating-point evaluator)

## How to Run
- Open `index.html` directly in any modern desktop or mobile browser. No build step or server is required.
