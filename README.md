# Smart Order Risk System

A hybrid e-commerce order risk scoring system combining business rules (`COD` order value, past returns) with a `LogisticRegression` risk probability score (`ml_prob`) to decide between **Hold - OTP Verification** and **Direct Dispatch** with human-readable explanations.

## Workflow
1. Prepare order features and train a `LogisticRegression` model to output risk probability (`ml_prob`).
2. Combine hard business rules (`payment_mode == "COD"` and `order_value > 2000`, `customer_past_returns >= 2`) with `ml_prob >= 0.65`.
3. Generate plain-English reasons for every decision.
4. Wrap the logic in a reusable `score_order()` function for single-order scoring.

## Sample Output (`score_order`)
- Risky order (`COD`, value `2600`, `1` past return, `ml_prob = 0.78`) -> `Hold - OTP Verification` (`Marked risky due to: COD + order_value > 2000, high ML risk (0.78)`)
- Low-risk order (`UPI`, value `1200`, `0` past returns, `ml_prob = 0.15`) -> `Direct Dispatch` (`Passed all rule and ML checks`)
