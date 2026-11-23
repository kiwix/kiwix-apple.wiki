**Automatic updates**
At the moment kiwix is automatically updated **every ~3 hours** by brew bot.

To check if the new version is out, run:
```
brew update
brew info kiwix
```

**Manually trigger**

**Prerequisites**
To open a PR from your terminal, you need the GitHub CLI (gh) installed and authenticated so Homebrew can fork the repository and submit the code on your behalf. 
```
# Install the GitHub CLI if you don't have it
brew install gh

# Login to your GitHub account (follow the on-screen prompts)
gh auth login
```

**Test the update locally (Optional but recommended)**
```
brew bump-cask-pr kiwix --version="NEW_VERSION_NUMBER" --dry-run
```

**Fire the live PR command**
```
brew bump-cask-pr kiwix --version="NEW_VERSION_NUMBER"
```


