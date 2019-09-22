There are several installation methods available :

- [Using precompiled binary](#using-precompiled-binary)
- [Building from source](#building-from-source)
- [Using Docker image](#using-docker-image)

## Using Precompiled Binary

Download the latest version of `shiori` from [the release page](https://github.com/RadhiFadlillah/shiori/releases/latest), then put it in your `PATH`. 

On Linux or MacOS, you can do it by adding this line to your profile file (either `$HOME/.bash_profile` or `$HOME/.profile`):

```
export PATH=$PATH:/path/to/shiori
```

Note that this will not automatically update your path for the remainder of the session. To do this, you should run:

```
source $HOME/.bash_profile
or
source $HOME/.profile
```

On Windows, you can simply set the `PATH` by using the advanced system settings.

## Building From Source

Shiori uses Go module so make sure you have `go >= 1.11` installed, then run:

```
go get -u -v github.com/go-shiori/shiori
```

### Cross Compiling For Windows:

1. You need mousetrap and go-windows-terminal-sequences:

```
go get github.com/inconshreveable/mousetrap
go get github.com/konsorten/go-windows-terminal-sequences
```
2. Now you need to install mingw-w64 for cross compiling:

```
$ sudo apt-get install gcc-mingw-w64
```

Now you can build for windows amd64 and i386 arch:

#### Winodws amd64 Build:

```
GOOS=windows GOARCH=amd64 CC=x86_64-w64-mingw32-gcc CGO_ENABLED=1 go build -o shiori_windows_amd64.exe github.com/go-shiori/shiori
```

#### Winodws i386 Build:

```
GOOS=windows GOARCH=386 CC=i686-w64-mingw32-gcc CGO_ENABLED=1 go build -o shiori_windows_i386.exe github.com/go-shiori/shiori
```

## Using Docker Image

To use Docker image, you can pull the latest automated build from Docker Hub :

```
docker pull radhifadlillah/shiori
```

If you want to build the Docker image on your own, Shiori already has its [Dockerfile](https://github.com/RadhiFadlillah/shiori/blob/master/Dockerfile), so you can build the Docker image by running :

```
docker build -t shiori .
```