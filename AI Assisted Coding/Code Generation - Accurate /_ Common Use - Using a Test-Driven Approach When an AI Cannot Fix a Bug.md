Start by asking the AI to fix the bug normally. If its first attempt does not resolve the issue, switch to a test-driven approach: require it to reproduce the bug in a failing test, then make a targeted code change until that test passes.

A useful follow-up prompt is:

> The previous fix did not resolve the bug. Use a test-driven approach: write a focused regression test that reproduces the reported behavior and confirm that it fails against the current code for the expected reason. Then fix the production code without weakening or removing the test. Run the test again and confirm it passes. Briefly explain the root cause and the code change.

This gives the AI a concrete target instead of allowing more speculative changes. The test becomes an executable definition of the broken behavior: it should fail before the correct fix and pass afterward.

## Why switch to a failing test

When an initial AI-generated fix fails, the problem may have been misunderstood, the change may have affected the wrong part of the code, or an important edge case may be missing. A failing reproduction establishes three things:

1. The bug can be reproduced.
2. The test captures the intended behavior.
3. A later passing result is evidence that the fix addresses the actual issue.

The test also remains in the codebase as a regression test. If someone reintroduces the same bug later, the test should fail again.

## The fallback sequence

1. Describe the bug, including inputs, expected behavior, and actual behavior.
2. Ask the AI for an initial fix and verify whether the bug is actually resolved.
3. If the bug remains, ask the AI to write a focused regression test that demonstrates the failure.
4. Run the test and confirm it fails for the expected reason.
5. Have the AI update the production code to address the root cause.
6. Run the same test again and confirm it passes.
7. Run the relevant existing test suite to check that the fix did not break nearby behavior.

## Important distinction: fix the code, not the test

Sometimes a test needs correction—for example, if it misunderstood the requirement or used invalid input. But once the test accurately captures the reported bug, do not change it just to obtain a passing result. The production code should change to satisfy the behavior the test defines.

A good final request to an AI is:

> Do not modify the regression test after it has been confirmed to reproduce the bug. Fix only the production code unless the test itself is demonstrably inconsistent with the stated requirement. Show the failing result before the fix and the passing result after it.

Used after an unsuccessful first attempt, this workflow replaces repeated guesswork with evidence: a reproducible failure followed by a verified passing test.