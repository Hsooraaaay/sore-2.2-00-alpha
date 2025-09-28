# sore-2.2-00-alpha
Solve updating problem
name: Daily Commit

on:
  schedule:
    - cron: '0 8 * * *'

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      - name: Update README
        run: |
          date >> log.txt
          git config user.name "YOUR_USERNAME"
          git config user.email "you@example.com"
          git add log.txt
          git commit -m "chore: daily commit"
          git push
