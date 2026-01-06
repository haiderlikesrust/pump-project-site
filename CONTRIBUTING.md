# Contributing to PUMP Project

Thank you for your interest in contributing! Every contribution you make earns you a share of the dev fees.

## How Rewards Work

1. **Make a Pull Request** - Add features, fix bugs, improve docs, anything!
2. **Get Merged** - Once your PR is merged, you're eligible for rewards
3. **Register Your Wallet** - Go to the dashboard and link your GitHub to your Solana wallet
4. **Get Paid** - Dev fees are distributed daily based on your contribution share

## Contribution Guidelines

### Adding Features

To add a new feature to the site:

1. Fork this repository
2. Edit `index.html`
3. Add your feature card in the features section:

```html
<div class="feature-card">
    <h3>[YOUR FEATURE NAME]</h3>
    <p>Description of what your feature does.</p>
    <div class="author">Added by: @your_github_username</div>
</div>
```

4. Submit a Pull Request

### Adding Tools/Utilities

Create a new file in the `/tools` directory with your utility, then link it from the main page.

### Adding Yourself to Contributors

Add your name to the contributors wall:

```html
<div class="contributor">@your_github_username</div>
```

## What Counts as a Contribution?

- **Code additions** - New features, tools, utilities
- **Bug fixes** - Fixing issues in existing code
- **Documentation** - Improving README, adding guides
- **Design improvements** - Better CSS, UI enhancements
- **Optimization** - Performance improvements

## Reward Calculation

Your share is calculated based on:
- **Lines Changed** = Additions + Deletions
- **Your Share** = Your Lines Changed / Total Lines Changed (in past 24h)

Example:
- You add 100 lines in a PR
- Total changes in 24h = 1000 lines
- Your share = 10%
- If 1 SOL is distributed, you get 0.1 SOL

## Code Style

- Keep it clean and readable
- Comment your code
- Follow existing patterns
- Test before submitting

## Questions?

Open an issue or join our community!

---

**Happy Contributing! 🚀**

