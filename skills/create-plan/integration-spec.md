# integration.md

English, terse. One integration test for the task's main path, written by `/integration-test`:

- **Test** — the test name and file.
- **Path** — the entry point and the request payload.
- **Arrange** — the data the actor has before the request.
- **Assert** — the stored state after the request: records, statuses, requests that left the process.
- **Domain** — the parametrize values: the whole domain the path serves, not only the value the task adds.
- **Mocks** — what leaves the process on this path.
- **Replaces** — the test of the same path that asserts only the response, if one exists.
- **Goes red when** — each production line of the change whose revert turns the test red.
- **Run** — the command for this test (`one-test` of `docs/agents/stack.md` «Commands»).
