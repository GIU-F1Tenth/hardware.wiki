# Commit Guidelines & PR Standards

Clear commit messages and well-structured pull requests make it easier for everyone to review, test, and integrate changes.

---

## Commit Message Format

We follow a **type: short description** format:


### Commit Types
- `feat`: new feature or hardware design
- `fix`: bug fix or correction to existing design
- `docs`: documentation changes (README, Wiki, manuals)
- `refactor`: design restructuring without changing functionality
- `test`: adding or updating tests/checklists

**Examples:**
feat: add front bumper CAD design
fix: correct motor mount hole spacing
docs: update wiring diagram in Docs/
refactor: reorganize CAD folder structure


### Commit Best Practices
- Use the **imperative mood**: “add feature” not “added feature”.
- Keep the first line under **50 characters**.
- Add an optional second paragraph for more details if needed.
- Commit often for logical changes — avoid huge “everything” commits.
- Test before committing.

---

## Pull Request Standards

### Before Opening a PR
- Sync your branch with `dev` to prevent merge conflicts.
- Test your changes locally and/or on the vehicle.
- Check that all related documentation is updated.

### PR Title Format
Follow the same `[type]: short description` format as commits.

Example:
feat: implement adjustable rear chassis mount


### PR Description
- Explain **what** you changed.
- Explain **why** you changed it.
- Add any relevant **installation or testing steps**.
- Link any related issues or tasks.

### PR Review & Approval
- At least **one team member** must approve before merging.
- Address all review comments before requesting another review.
- Keep PRs **focused** — avoid mixing unrelated changes.

---

## Merging Process
1. PR → `dev` branch for testing.
2. Team tests changes on the vehicle.
3. Once stable and approved, merge `dev` into `main`.

---

[← Team Rules & Contribution Process](Team-Rules-and-Contribution-Process) | [Next → Repository Conventions](Repository-Conventions)

