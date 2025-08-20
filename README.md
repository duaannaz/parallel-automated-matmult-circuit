# Parallel-Automated-MatMult-Circuit
It is a Matrix Multiplication circuit, with the core of 8x12 into 12x8 dimensions. It stores input matrices in Input RAMs for both A and B (input) matrices in parallel. 

## Data Flow of the Circuit:

- Each 2x2 block row from A and 2x2 block column from B is sent to the core.
- The core executes the Matrix Multiplication Operation and produces the first 2x2 block of output matrix C.
- The results are then stored in (four) output RAMs to store each value of the 2x2 matrix.
- The circuit repeats this flow until the whole matrix multiplication is done.
- The circuit can execute up to 4 matrix multiplications sequentially.

### It is an automated circuit, and all the automations are done using simple program counters and logic gates.


Software used to build the circuit: Logism Evolution
