# Test-driven development

Write one failing test, make it pass with the least code, and repeat. The
point is tests worth keeping. "Tests and proof" in `standards` says what makes
one, and when to mock.

## Pick the seams first

A seam is the public interface where you test: a function's signature, an
HTTP endpoint, a rendered component. Tests go at seams, never against
internals.

Before writing tests, write down which seams you'll test and what each one
catches. Spend tests on the critical paths and the tricky logic, not on every
edge case. If the right seam isn't clear, ask the user before you start.

## The loop

1. **Red.** Write one test for the next behavior. Run it and watch it fail for
   the reason you expect.
2. **Green.** Write the least code that makes it pass. Don't build for tests
   you haven't written yet.
3. **Repeat.** One behavior per cycle. Let each cycle shape the next test. A
   batch of tests written before any code checks what you imagined, not what
   you learned.

Once everything is green, run the `standards` simplify pass. Refactoring is a
separate step from the loop.

## Writing the test

- **Verify through the interface, not around it.** After `createUser`, read the
  user back with `getUser`, not with a database query.
- **Assert on results.** Asserting on call counts or call order is a warning
  sign, unless the count or order is the behavior, like a retry limit. Name the
  test for what the code does, not how.
- **Make the edges easy to mock.** Pass dependencies in instead of creating
  them inside. Give each external call its own function instead of one generic
  fetcher, so each mock returns one fixed shape.
