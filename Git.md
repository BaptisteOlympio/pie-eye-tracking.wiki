# Git and devcontainer. 
So far, use sudo mode with git. ALWAYS. Problem of permission.

# Git and submodule.
After checkout a branch, submodules don't get updated automatically, you need to run :
```bash
sudo git submodule update --init --recursive
```

When you commit, always check that files you add in staged directory are file you want. 