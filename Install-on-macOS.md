# Install UniqueBible App on macOS

For an example:

To install, run on terminal:

1. Install brew, read https://brew.sh

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

2. Install pyenv

```
brew install pyenv
```

3. Install python3

```
pyenv install 3.11.9
```

4. Install Uniquebible

```
cd ~
python3 -m venv ub
source ub/bin/activate
pip install --upgrade uniquebible
# bash users
echo "alias uniquebible='. $(pwd)/ub/bin/activate && $(which ubgui)'" >> ~/.bashrc
source ~/.bashrc
# zsh users
echo "alias uniquebible='. $(pwd)/ub/bin/activate && $(which ubgui)'" >> ~/.zprofile
source ~/.zprofile
```

To start UniqueBible App, run on terminal:

```
uniquebible
```
