# Bash in common use

## Wiki
### Remember git users
```bash
sudo apt-get install libsecret-1-0 libsecret-1-dev
cd /usr/share/doc/git/contrib/credential/libsecret
sudo make
git config --global credential.helper /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret
```

### Configure Rime input method

#### deprecated Sync vim configuration
```bash
git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```
#### Vim Plug
```shell
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```
link, install .vimrc
#### YCM
```bash
sudo apt install build-essential cmake vim-nox python3-dev
sudo apt install mono-complete golang nodejs default-jdk npm
cd xxx
python3 install.py --all
```

#### questions
curl permission denied in snap but work in apt

## To sugar it

```bash
nohup typora . >/dev/null 2>&1 &
```


