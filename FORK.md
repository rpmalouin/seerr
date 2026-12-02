# Fork Explanation and Support Standard

## Why This Fork Exists
This fork exists for two reasons, and the first one is smaller than it was originally believed to be:

1. **First-run admin provisioning.** If the user table is empty and `ADMIN_EMAIL` /
   `ADMIN_PASSWORD` are set, the server creates that admin at boot instead of requiring
   the setup wizard.
2. **Defense-in-depth on settings routes.** The settings router is already mounted behind
   `isAuthenticated(Permission.ADMIN)` upstream (`server/routes/index.ts`), so this fork's
   per-route middleware is a second layer, not the missing gate it was once documented as.
   If you are comparing forks for a security fix, check the mount before assuming one is
   missing — `MEMORY.md` records the measured history of that correction.

## Our Standard: You Fork, You Support
We believe in the principle that if you fork a repository, you take on the responsibility of supporting that fork. This means:
- Keeping your fork up to date with upstream changes if you wish to stay current.
- Addressing any issues that arise in your fork.
- Being transparent about the differences between your fork and the upstream repository.
- Contributing back to upstream when possible, especially for bug fixes and improvements that benefit the broader community.

The per-route checks in this fork are defence-in-depth only; upstream's router mount is the primary gate. Fork commits are published, so sync by merging upstream (`git fetch upstream develop && git merge upstream/develop`), never by re-basing.

## How to Use This Fork
If you choose to use this fork, please:
1. Review the changes in `MEMORY.md` to understand what has been modified.
2. Monitor the upstream Seerr repository for updates and consider rebasing or merging those updates into this fork as needed.
3. If you encounter issues, first check if they are related to the changes made in this fork.
4. Consider contributing your improvements back to upstream Seerr.

## License
This fork maintains the same license as the upstream Seerr project (MIT License). See the [LICENSE](./LICENSE) file for details.