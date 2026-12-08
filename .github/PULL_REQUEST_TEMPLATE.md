## Description

<!-- Provide a clear and concise description of your changes -->

## Type of Change

<!-- Mark the relevant option with an 'x' -->

- [ ] 🐛 Bug fix (non-breaking change which fixes an issue)
- [ ] ✨ New feature (non-breaking change which adds functionality)
- [ ] 💥 Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] 📝 Documentation update
- [ ] 🎨 Code style update (formatting, renaming)
- [ ] ♻️ Refactoring (no functional changes)
- [ ] ⚡ Performance improvement
- [ ] ✅ Test update
- [ ] 🔧 Build/config update
- [ ] 🔒 Security fix

## Related Issues

<!-- Link to related issues using #issue_number -->

Closes #
Related to #

## Changes Made

<!-- List the specific changes made in this PR -->

-
-
-

## Testing

<!-- Describe the tests you ran to verify your changes -->

- [ ] All existing tests pass
- [ ] Added new tests for new functionality
- [ ] Tested on multiple Python versions (3.10, 3.11, 3.12)
- [ ] Tested on multiple platforms (Linux, macOS, Windows)
- [ ] Manual testing performed

### Test Commands Run

```bash
# Example:
pytest tests/
pytest -m "not llm"  # Skip LLM tests that require API key
```

## PR shepherding

<!-- Report the evidence and decision for this PR, not a batch approval. -->
- Group PRs by blocker for diagnosis and preparation. Run final CI and merge one PR at a time against the actual target branch; recheck later PRs after each landing.
- Record the repository, PR number, exact action, head SHA, and base SHA for each decision. If any changes, revalidate the evidence and approval before acting. After merging, verify the PR state and landed commit on the target branch.
- Verify approved signatures over the full applicable commit range. Check every required result on the exact head or its GitHub-generated integration commit tied to that head and base. Verify the expected reporting app when configured; list passed, pending, failed, and skipped separately. A skip is not a pass, and an absent essential gate is not evidence of readiness.
- Classify risk from the actual diff, not the title, label, or extension. Only a named, owner-approved, genuinely low-risk docs PR is eligible for native auto-merge, and only if all essential gates are enforced. Command, credential, or permission guidance requires appropriate human review. Behavior changes require independent review and an explicit owner decision; do not use native auto-merge for them.

## Checklist

<!-- Mark completed items with an 'x' -->

- [ ] My code follows the project's code style (Black, Ruff)
- [ ] I have performed a self-review of my code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] I have updated the CHANGELOG.md (if applicable)
- [ ] Pre-commit hooks pass without errors

## Screenshots (if applicable)

<!-- Add screenshots to help explain your changes -->

## Additional Context

<!-- Add any other context about the PR here -->

## License Acknowledgment

- [ ] I confirm that my contributions are made under the Fair Source License 0.9 and will automatically convert to Apache 2.0 on January 1, 2029
- [ ] I have read and agree to the [Contributing Guidelines](../CONTRIBUTING.md)

---

**For Reviewers:**

- [ ] Code quality and style
- [ ] Test coverage
- [ ] Documentation updates
- [ ] Breaking changes identified
- [ ] Security considerations reviewed
- [ ] Performance impact assessed
