- [Download](https://golang.org/dl/) Golang binary distribution.

Extract archive into `/usr/local`:
```
$ sudo tar -C /usr/local -xzf go$VERSION.$OS-$ARCH.tar.gz
```

Add `export PATH=$PATH:/usr/local/go/bin` to `~/.bashrc`.

```
. ~/.bashrc
```