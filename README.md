# Hashira-Placements-Assignment
Sure 👍 here’s a compact version of the approach that you can copy–paste directly:

---

Approach:

* Parse the JSON input and extract `n`, `k`, and the given points.
* For each point, treat the key index as the x-coordinate and convert the `"value"` from its specified `"base"` into a decimal integer for the **y-coordinate**.
* Select any `k` such points, since `k` points uniquely determine a polynomial of degree `k-1`.
* Apply the Lagrange interpolation formula to reconstruct the polynomial
* Evaluate this polynomial at `x = 0` to recover the secret (constant term).
* Use arbitrary-precision integers (like `BigInteger`) to handle large values and avoid overflow.
* Finally, output the computed result.
