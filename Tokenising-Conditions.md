## Overview
After the conditions have been processed and adjusted via our regex algorithm, the next step is to parse it into a list of tokens which our algorithm will then read from. Here is a rough overview including examples of the logic involved in this step.
1. An opening and closing bracket is added to all conditions
2. Split on (, ), &&, ||
3. Split on keywords

### Simple Parsing (, ), &&, ||

Original: `COMP1511 || DPST1091 || COMP1911 || COMP1917`
Tokenised: `COMP1511 || DPST1091 || COMP1911 || COMP1917`
