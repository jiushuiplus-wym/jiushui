# Pull Request workflow

1. Create a branch from `main`:

   ```powershell
   git switch main
   git pull
   git switch -c feature/your-change
   ```

2. Commit and push the change:

   ```powershell
   git add .
   git commit -m "Describe the change"
   git push -u origin feature/your-change
   ```

3. Create a pull request:

   ```powershell
   gh pr create --base main --fill
   ```
